# 视图与命令

右栏面板、页面内嵌面板、表格与命令。

```space-lua
-- priority: 10

local function masked()
  return config.get("stock.maskPersonal", false) == true
end

local function redUp()
  return config.get("stock.redUp", true) == true
end

local function trendClass(pct)
  if type(pct) ~= "number" or pct == 0 then return "stock-flat" end
  if pct > 0 then return redUp() and "stock-up" or "stock-down" end
  return redUp() and "stock-down" or "stock-up"
end

local function muted(text)
  return dom.span { class = "stock-muted", text }
end

--- 自选代码是否已有行情（兼容 000300 → sh000300 这类无前缀指数写法）
local function hasQuote(seen, code)
  if seen[stock.lookupKey(code)] then return true end
  if not stock.isIndexCode(code) then
    local bare = stock.normalizeCode(code)
    for _, prefix in ipairs({ "sh", "sz", "bj" }) do
      if seen[prefix .. bare] then return true end
    end
  end
  return false
end

local function buildRows(st)
  local posMap = stock.positions()
  local seen = {}
  local out = {}

  for _, q in ipairs(st.quotes) do
    seen[q.code] = true
    local pos = posMap[q.code]
    out[#out + 1] = {
      code = q.code,
      name = q.name,
      price = q.price,
      change = q.change,
      changePct = q.changePct,
      prevClose = q.prevClose,
      amount = q.amount,
      pos = pos,
      stats = stock.positionStats(pos, q.price, q.prevClose),
    }
  end

  --- 还没拿到行情的自选也列出来，避免「代码凭空消失」
  for _, code in ipairs(stock.symbols()) do
    if not hasQuote(seen, code) then
      local key = stock.lookupKey(code)
      out[#out + 1] = {
        code = key,
        name = code,
        missing = true,
        pos = posMap[key],
      }
    end
  end
  return out
end

local function totals(list)
  local costValue, marketValue, count = 0, 0, 0
  for _, row in ipairs(list) do
    if row.stats then
      count = count + 1
      costValue = costValue + row.stats.costValue
      marketValue = marketValue + row.stats.marketValue
    end
  end
  if count == 0 then return nil end
  local profit = marketValue - costValue
  return {
    count = count,
    costValue = costValue,
    marketValue = marketValue,
    profit = profit,
    profitPct = costValue > 0 and (profit / costValue * 100) or 0,
  }
end

-- ------------------------------------------------------------------- 页面区块

local function failureBlock(st)
  if #st.failures == 0 then return nil end
  local lines = {}
  for _, f in ipairs(st.failures) do
    lines[#lines + 1] = dom.div { class = "stock-failure", f.fn .. "：" .. tostring(f.error) }
  end
  return dom.div { class = "stock-failures", lines }
end

local function overviewBlock(st)
  local ov = st.overview
  if not ov then return nil end
  local cards = {}
  for _, idx in ipairs(ov.indices) do
    cards[#cards + 1] = dom.div {
      class = "stock-card",
      dom.div { class = "stock-card-name", idx.name },
      dom.div { class = "stock-card-price " .. trendClass(idx.changePct), stock.fmtPrice(idx.price) },
      dom.div { class = "stock-card-pct " .. trendClass(idx.changePct), stock.fmtPct(idx.changePct) },
    }
  end
  local breadth = st.breadth
  return dom.div {
    class = "stock-overview",
    dom.div { class = "stock-card-grid", cards },
    dom.div {
      class = "stock-overview-foot",
      dom.span { "两市成交 " .. stock.fmtAmount(ov.totalAmount) },
      breadth and dom.span {
        class = "stock-muted",
        string.format("涨 %d · 平 %d · 跌 %d", breadth.up, breadth.flat, breadth.down),
      },
    },
  }
end

local function header(st, list)
  local t = totals(list)
  local parts = {
    dom.span { class = "stock-chip", stock.sessionLabel() },
    dom.span { class = "stock-muted", st.at and ("最近刷新 " .. os.date("%m-%d %H:%M", st.at)) or "尚未刷新" },
    widgets.button("刷新", function() stock.refresh() end),
  }
  if t and not masked() then
    parts[#parts + 1] = dom.span {
      class = "stock-total",
      "市值 " .. stock.fmtNum(t.marketValue, 2),
      dom.span {
        class = trendClass(t.profit),
        "　盈亏 " .. stock.fmtSignedNum(t.profit, 2) .. "（" .. stock.fmtPct(t.profitPct) .. "）",
      },
    }
  end
  return dom.div { class = "stock-header", parts }
end

local function logBlock(st)
  local lines = {}
  for _, e in ipairs(st.log) do
    local status = e.ok and "OK" or "失败"
    local detail = e.error and (" · " .. tostring(e.error)) or (" · " .. tostring(e.count or 0) .. " 条")
    lines[#lines + 1] = dom.div {
      class = "stock-log-line " .. (e.ok and "stock-log-ok" or "stock-log-fail"),
      string.format("%s  %s  %s  %dms%s", os.date("%H:%M:%S", e.at), e.fn, status, e.ms or 0, detail),
    }
  end
  if #lines == 0 then return nil end
  return dom.details {
    class = "stock-log",
    dom.summary { "请求日志（" .. #lines .. "）" },
    lines,
  }
end

-- ---------------------------------------------------------------------- 表格

local function editPosition(row)
  local label = row.name or row.code
  local shares = editor.prompt(label .. " 持仓数量（股，留空清除持仓）", "")
  if shares == nil then return end
  shares = (shares:gsub(",", ""))
  if shares == "" then
    if row.pos then
      stock.removePosition(row.code)
      editor.flashNotification("已清除 " .. label .. " 的持仓")
    end
    return
  end
  local cost = editor.prompt(label .. " 成本价", row.pos and tostring(row.pos.cost) or "")
  if cost == nil then return end
  cost = (cost:gsub(",", ""))
  local s, c = tonumber(shares), tonumber(cost)
  if not s or not c or s <= 0 or c <= 0 then
    editor.flashNotification("持仓数量与成本价需为正数", "error")
    return
  end
  stock.setPosition(row.code, s, c)
  editor.flashNotification(string.format("已记录 %s：%s 股 @ %.3f", label, stock.fmtShares(s), c))
end

local function removeSymbol(row)
  local list = stock.symbols()
  local key = row.code
  for i, code in ipairs(list) do
    if stock.lookupKey(code) == key then
      table.remove(list, i)
      break
    end
  end
  stock.setSymbols(list)
  editor.flashNotification("已移除 " .. (row.name or row.code))
end

local function tableWidget(list)
  local hide = masked()
  return widgets.table(list, {
    stateKey = "stock-watchlist",
    limit = false,
    empty = "还没有自选。运行 **Stock: 添加自选** 添加证券。",
    columns = {
      {
        label = "名称",
        attribute = "name",
        sortable = true,
        filter = true,
        width = "minmax(8rem, 1.4fr)",
        render = function(o)
          if o.missing then
            return dom.div { class = "stock-name-cell", dom.div { class = "stock-name", o.name }, muted("待刷新") }
          end
          return dom.div {
            class = "stock-name-cell",
            dom.div { class = "stock-name", o.name },
            dom.div { class = "stock-code", o.code:upper() },
          }
        end,
      },
      {
        label = "最新",
        value = function(o) return o.price end,
        sortable = true,
        render = function(o)
          if o.missing then return muted("-") end
          return dom.span { class = trendClass(o.changePct), stock.fmtPrice(o.price) }
        end,
      },
      {
        label = "涨跌幅",
        value = function(o) return o.changePct end,
        sortable = true,
        filter = true,
        render = function(o)
          if o.missing then return muted("-") end
          return dom.span { class = trendClass(o.changePct), stock.fmtPct(o.changePct) }
        end,
      },
      {
        label = "涨跌额",
        value = function(o) return o.change end,
        sortable = true,
        render = function(o)
          if o.missing then return muted("-") end
          return dom.span { class = trendClass(o.change), stock.fmtSignedNum(o.change) }
        end,
      },
      {
        label = "成交额",
        value = function(o) return o.amount end,
        sortable = true,
        render = function(o)
          if o.missing then return muted("-") end
          return stock.fmtAmount(o.amount)
        end,
      },
      {
        label = "持仓",
        value = function(o) return o.stats and o.stats.shares or nil end,
        sortable = not hide,
        render = function(o)
          if hide then return muted("****") end
          if not o.stats then return muted("-") end
          return stock.fmtShares(o.stats.shares) .. " 股"
        end,
      },
      {
        label = "浮动盈亏",
        value = function(o) return o.stats and o.stats.profit or nil end,
        sortable = not hide,
        width = "minmax(8rem, 1.2fr)",
        render = function(o)
          if hide then return muted("****") end
          if not o.stats then return muted("-") end
          return dom.div {
            class = "stock-pnl",
            dom.span { class = trendClass(o.stats.profit), stock.fmtSignedNum(o.stats.profit) },
            dom.div { class = "stock-code", stock.fmtPct(o.stats.profitPct) },
          }
        end,
      },
    },
    actions = {
      { label = "录入持仓", icon = "wallet", run = editPosition },
      { label = "删除自选", icon = "trash", destructive = true, run = removeSymbol },
    },
  })
end

local function hintBlock()
  return widget.markdownBlock([[
**还没有自选证券。**

1. 在 **Workbench → Configuration → 行情** 填写 **AKTools 服务地址**（例如 `http://127.0.0.1:8080`）
2. 运行 **Stock: 添加自选**，输入 6 位股票/ETF 代码或 `sh000001` 形式的指数
3. 运行 **Stock: 刷新自选行情** 拉取数据

行情只在手动刷新时请求，没有定时任务。
]])
end

-- ---------------------------------------------------------------------- 面板

--- 可放在页面里（`${stock.panel()}`）也可以挂在右栏视图
function stock.panel()
  return widget.new {
    display = "block",
    refreshOn = { "stock:refreshed" },
    content = function()
      local st = stock.state()
      local list = buildRows(st)
      local tablePart = nil
      if #list > 0 then tablePart = tableWidget(list) end
      return widget.html(dom.div {
        class = "stock-panel",
        failureBlock(st),
        overviewBlock(st),
        header(st, list),
        tablePart,
        #list == 0 and hintBlock() or nil,
        logBlock(st),
      })
    end,
  }
end

-- ---------------------------------------------------------------------- 命令

command.define {
  name = "Stock: 刷新自选行情",
  icon = "refresh-cw",
  run = function() stock.refresh() end,
}

command.define {
  name = "Stock: 添加自选",
  icon = "plus",
  run = function()
    local raw = editor.prompt("证券代码：6 位股票/ETF，或 sh000001 形式的指数")
    if raw == nil then return end
    local code = (raw:gsub("%s", ""))
    if code == "" then return end
    local list = stock.symbols()
    for _, c in ipairs(list) do
      if c:lower() == code:lower() then
        editor.flashNotification("已在自选中：" .. code, "warning")
        return
      end
    end
    table.insert(list, code)
    stock.setSymbols(list)
    editor.flashNotification("已添加 " .. code .. "，运行 Stock: 刷新自选行情 获取数据")
  end,
}

command.define {
  name = "Stock: 隐藏/显示持仓信息",
  icon = "eye-off",
  run = function()
    local target = not masked()
    config.persist("stock.maskPersonal", target)
    event.dispatch("stock:refreshed", {})
    editor.flashNotification(target and "持仓信息已隐藏" or "持仓信息已显示")
  end,
}

view.define {
  name = "stock.watchlist",
  title = "A股自选",
  command = "Stock: 打开自选行情",
  dock = "rhs",
  widget = stock.panel(),
}
```
