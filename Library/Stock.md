---
name: Library/Stock
tags: meta/library
description: A 股自选行情：自选报价、大盘速览、持仓盈亏与请求日志，数据来自自部署的 AKTools。
author: linux
---

# A 股自选行情

通过自部署的 [AKTools](https://aktools.akfamily.xyz/) 获取 A 股 / ETF / 指数行情。

- 配置：**Workbench → Configuration → 行情**
- 添加证券：命令 **Stock: 添加自选**
- 拉取行情：命令 **Stock: 刷新自选行情**
- 右栏常驻：命令 **Stock: 打开自选行情**
- 任意页面内嵌：`${stock.panel()}`

行情只在手动刷新时请求，没有定时任务；自选、持仓与上次快照只存在本机。


## 配置项

`-- boot: true` 让 `config.define` 在首次渲染前生效。

```space-lua
-- boot: true
-- priority: 30
config.defineCategory {
  name = "行情",
  description = "A 股自选行情（通过自部署的 AKTools 获取数据）",
  priority = 60,
}

config.define("stock.serverUrl", {
  type = "string",
  default = "",
  description = "AKTools 服务地址，例如 http://127.0.0.1:8080。留空时不会发出任何请求。",
  ui = { category = "行情", label = "AKTools 服务地址", priority = 30 },
})

config.define("stock.token", {
  type = "string",
  default = "",
  description = "AKTools 开启鉴权时填写。该值以明文保存在 Library/Config 中，并随空间同步。",
  ui = { category = "行情", label = "访问令牌", priority = 20, inputType = "password" },
})

config.define("stock.redUp", {
  type = "boolean",
  default = true,
  description = "开启时红涨绿跌（A 股习惯），关闭时绿涨红跌。",
  ui = { category = "行情", label = "红涨绿跌", priority = 10 },
})

config.define("stock.maskPersonal", {
  type = "boolean",
  default = false,
  description = "开启后持仓数量、成本与盈亏一律显示为 ****。",
  ui = { category = "行情", label = "隐藏持仓信息", priority = 5 },
})
```


## 数据层

AKTools 请求、字段归一化、持仓计算与快照缓存。请求经 `net.proxyFetch` 由 SilverBullet 服务端转发，无需处理 CORS。

```space-lua
-- priority: 20
stock = stock or {}

local ETF_PREFIX = { ["15"] = true, ["50"] = true, ["51"] = true, ["56"] = true, ["58"] = true }

--- 大盘速览展示的主要指数（新浪指数列表中均有数据）
local MARKET_INDEX_CODES = {
  "sh000001", -- 上证指数
  "sz399001", -- 深证成指
  "sz399006", -- 创业板指
  "sh000688", -- 科创 50
  "sh000300", -- 沪深 300
  "sh000905", -- 中证 500
  "sh000852", -- 中证 1000
  "sh000016", -- 上证 50
}

local SH_TOTAL_AMOUNT_CODE = "sh000002"
local SZ_TOTAL_AMOUNT_CODE = "sz399107"

local SESSION_LABEL = {
  pre = "未开盘",
  trading = "交易中",
  lunch = "午间休市",
  closed = "已收盘",
  weekend = "周末休市",
}

local STATE = {
  quotes = {},
  overview = nil,
  breadth = nil,
  at = nil,
  failures = {},
  log = {},
}
local stateLoaded = false

local function trimSlash(s)
  return (tostring(s or ""):gsub("/+$", ""))
end

local function num(v)
  if v == nil or v == "" then return nil end
  local n = tonumber(v)
  if n == nil or n ~= n then return nil end
  return n
end

local function nowMs()
  return os.clock() * 1000
end

-- ---------------------------------------------------------------- 代码与格式化

--- 去掉市场前缀：sh600000 → 600000
function stock.normalizeCode(raw)
  return (tostring(raw or ""):gsub("^%a%a", ""))
end

--- 指数代码带市场前缀，例如 sh000001、sz399006
function stock.isIndexCode(code)
  return tostring(code or ""):match("^%a%a%d+$") ~= nil
end

function stock.isEtfCode(code)
  local c = stock.normalizeCode(code)
  return ETF_PREFIX[c:sub(1, 2)] == true
end

--- 行情缓存的 key：指数用带前缀小写，其余用 6 位代码
function stock.lookupKey(code)
  if stock.isIndexCode(code) then return tostring(code):lower() end
  return stock.normalizeCode(code)
end

function stock.fmtPrice(v)
  if type(v) ~= "number" then return "-" end
  return string.format("%.2f", v)
end

function stock.fmtPct(v)
  if type(v) ~= "number" then return "-" end
  return string.format("%+.2f%%", v)
end

--- 给整数部分插入千分位分隔符
local function groupDigits(int)
  local out, i = "", #int
  while i > 3 do
    out = "," .. int:sub(i - 2, i) .. out
    i = i - 3
  end
  return int:sub(1, i) .. out
end

function stock.fmtNum(v, digits)
  if type(v) ~= "number" then return "-" end
  local s = string.format("%." .. (digits or 2) .. "f", v)
  local sign, int, dec = s:match("^(%-?)(%d+)%.(%d+)$")
  if not int then
    sign, int = s:match("^(%-?)(%d+)$")
    if not int then return s end
    return sign .. groupDigits(int)
  end
  return sign .. groupDigits(int) .. "." .. dec
end

function stock.fmtSignedNum(v, digits)
  if type(v) ~= "number" then return "-" end
  local s = stock.fmtNum(v, digits)
  if v > 0 then return "+" .. s end
  return s
end

function stock.fmtShares(v)
  if type(v) ~= "number" then return "-" end
  if v % 1 == 0 then return stock.fmtNum(v, 0) end
  return stock.fmtNum(v, 3)
end

--- 成交额：万/亿/万亿
function stock.fmtAmount(v)
  if type(v) ~= "number" or v == 0 then return "-" end
  local abs = math.abs(v)
  if abs >= 1e12 then return string.format("%.2f万亿", v / 1e12) end
  if abs >= 1e8 then return string.format("%.2f亿", v / 1e8) end
  if abs >= 1e4 then return string.format("%.2f万", v / 1e4) end
  return string.format("%.0f", v)
end

-- ---------------------------------------------------------------------- 时间

--- 上海时区的分钟数与星期（1 = 周日）
local function shanghaiClock()
  local t = os.date("!*t", os.time() + 8 * 3600)
  return t.wday, t.hour * 60 + t.min
end

--- 交易时段：pre / trading / lunch / closed / weekend（不含节假日判断）
function stock.marketSession()
  local wday, minutes = shanghaiClock()
  if wday == 1 or wday == 7 then return "weekend" end
  if minutes < 9 * 60 + 15 then return "pre" end
  if minutes <= 11 * 60 + 30 then return "trading" end
  if minutes < 13 * 60 then return "lunch" end
  if minutes <= 15 * 60 then return "trading" end
  return "closed"
end

function stock.sessionLabel(session)
  return SESSION_LABEL[session or stock.marketSession()] or ""
end

-- ---------------------------------------------------------------- 本地持久化

function stock.symbols()
  local v = clientStore.get("stock.symbols")
  if type(v) ~= "table" then return {} end
  return v
end

function stock.setSymbols(list)
  clientStore.set("stock.symbols", list)
  event.dispatch("stock:refreshed", {})
end

--- code → { shares = number, cost = number }
function stock.positions()
  local v = clientStore.get("stock.positions")
  if type(v) ~= "table" then return {} end
  return v
end

function stock.setPosition(code, shares, cost)
  local map = stock.positions()
  map[code] = { shares = shares, cost = cost }
  clientStore.set("stock.positions", map)
  event.dispatch("stock:refreshed", {})
end

function stock.removePosition(code)
  local map = stock.positions()
  map[code] = nil
  clientStore.set("stock.positions", map)
  event.dispatch("stock:refreshed", {})
end

function stock.state()
  if not stateLoaded then
    stateLoaded = true
    local cached = clientStore.get("stock.snapshot")
    if type(cached) == "table" then
      STATE.quotes = cached.quotes or {}
      STATE.overview = cached.overview
      STATE.breadth = cached.breadth
      STATE.at = cached.at
    end
  end
  return STATE
end

-- ------------------------------------------------------------------ 持仓计算

--- 单只证券的持仓收益；持仓无效或缺少有效行情价时返回 nil
function stock.positionStats(pos, price, prevClose)
  if type(pos) ~= "table" then return nil end
  local shares = num(pos.shares)
  local cost = num(pos.cost)
  if not shares or not cost or shares <= 0 or cost <= 0 then return nil end
  if type(price) ~= "number" or price <= 0 then return nil end
  local costValue = shares * cost
  local marketValue = shares * price
  local profit = marketValue - costValue
  local dayProfit = nil
  local dayProfitPct = nil
  if type(prevClose) == "number" and prevClose > 0 then
    dayProfit = shares * (price - prevClose)
    dayProfitPct = dayProfit / (shares * prevClose) * 100
  end
  return {
    shares = shares,
    cost = cost,
    costValue = costValue,
    marketValue = marketValue,
    profit = profit,
    profitPct = costValue > 0 and (profit / costValue * 100) or 0,
    dayProfit = dayProfit,
    dayProfitPct = dayProfitPct,
  }
end

-- ------------------------------------------------------------------ HTTP

local function recordLog(entry)
  table.insert(STATE.log, 1, entry)
  while #STATE.log > 50 do
    table.remove(STATE.log)
  end
end

--- 调用 AKTools：GET {base}/api/public/{函数名}，参数走查询字符串。
--- 返回解析后的 Lua 表；失败时返回 nil 与错误信息。
function stock.api(fnName, params)
  local base = trimSlash(config.get("stock.serverUrl", ""))
  if base == "" then
    return nil, "尚未配置 AKTools 服务地址"
  end
  local parts = {}
  for k, v in pairs(params or {}) do
    parts[#parts + 1] = encoding.urlEncode(tostring(k)) .. "=" .. encoding.urlEncode(tostring(v))
  end
  local url = base .. "/api/public/" .. fnName
  if #parts > 0 then url = url .. "?" .. table.concat(parts, "&") end

  local headers = {}
  local token = config.get("stock.token", "")
  if token and token ~= "" then
    headers["Authorization"] = "Bearer " .. token
  end

  local started = nowMs()
  local ok, res = pcall(function()
    return net.proxyFetch(url, { headers = headers })
  end)
  local ms = math.floor(nowMs() - started)

  if not ok then
    local detail = tostring(res)
    recordLog { fn = fnName, url = url, at = os.time(), ok = false, ms = ms, error = detail }
    return nil, "无法连接 " .. url .. "（" .. detail .. "）"
  end
  if type(res) ~= "table" or not res.ok then
    local status = type(res) == "table" and res.status or 0
    local error
    if status == 401 or status == 403 then
      error = "AKTools 鉴权失败（HTTP " .. status .. "），请检查访问令牌"
    elseif status ~= 0 then
      error = "AKTools 返回 HTTP " .. status .. "（" .. fnName .. "）"
    else
      error = "AKTools 请求失败（" .. fnName .. "）"
    end
    recordLog { fn = fnName, url = url, at = os.time(), ok = false, ms = ms, error = error }
    return nil, error
  end

  local body = res.body
  if type(body) ~= "table" then
    local error = "AKTools 返回内容不是列表（" .. fnName .. "）"
    recordLog { fn = fnName, url = url, at = os.time(), ok = false, ms = ms, error = error }
    return nil, error
  end
  recordLog {
    fn = fnName,
    url = url,
    at = os.time(),
    ok = true,
    ms = ms,
    count = #body,
  }
  return body
end

-- ------------------------------------------------------------------ 行情刷新

local function toQuote(code, row)
  return {
    code = code,
    name = row["名称"] or code,
    price = num(row["最新价"]) or 0,
    change = num(row["涨跌额"]) or 0,
    changePct = num(row["涨跌幅"]) or 0,
    open = num(row["今开"]) or 0,
    prevClose = num(row["昨收"]) or 0,
    high = num(row["最高"]) or 0,
    low = num(row["最低"]) or 0,
    bid = num(row["买入"]),
    ask = num(row["卖出"]),
    volume = num(row["成交量"]) or 0,
    amount = num(row["成交额"]) or 0,
  }
end

--- 由指数行情构造大盘速览；沪市成交量单位为手，这里统一换成股
function stock.buildOverview(lookup)
  local indices = {}
  for _, code in ipairs(MARKET_INDEX_CODES) do
    local q = lookup[code]
    if q then
      indices[#indices + 1] = {
        code = code,
        name = q.name,
        price = q.price,
        change = q.change,
        changePct = q.changePct,
        prevClose = q.prevClose,
        amount = q.amount,
        volume = code:sub(1, 2) == "sh" and q.volume * 100 or q.volume,
      }
    end
  end
  if #indices == 0 then return nil end
  local sh = lookup[SH_TOTAL_AMOUNT_CODE]
  local sz = lookup[SZ_TOTAL_AMOUNT_CODE]
  local shAmount = sh and sh.amount or 0
  local szAmount = sz and sz.amount or 0
  return {
    indices = indices,
    shAmount = shAmount,
    szAmount = szAmount,
    totalAmount = shAmount + szAmount,
    at = os.time(),
  }
end

--- 拉取自选行情（股票 / ETF / 指数三类数据源，任一失败不影响其它）
function stock.refresh()
  local symbols = stock.symbols()
  local st = stock.state()
  local lookup, bareIndex = {}, {}
  local quotes = {}
  local failures = {}
  local fetched = 0
  local breadth = nil

  local wanted = {}
  for _, code in ipairs(symbols) do
    wanted[stock.lookupKey(code)] = true
  end
  for _, code in ipairs(MARKET_INDEX_CODES) do wanted[code] = true end
  wanted[SH_TOTAL_AMOUNT_CODE] = true
  wanted[SZ_TOTAL_AMOUNT_CODE] = true

  --- 只保留自选与大盘速览用得到的行，避免把全市场 5000+ 条都留在内存里
  local function merge(rows, kind)
    local up, down, flat = 0, 0, 0
    for _, row in ipairs(rows) do
      local raw = tostring(row["代码"] or "")
      if raw ~= "" then
        local code
        if kind == "index" then
          code = raw:lower()
          local bare = stock.normalizeCode(raw)
          if bareIndex[bare] == nil then bareIndex[bare] = code end
        else
          code = stock.normalizeCode(raw)
        end
        if kind == "index" or wanted[code] then
          lookup[code] = toQuote(code, row)
        end
        if kind == "stock" then
          local pct = num(row["涨跌幅"]) or 0
          if pct > 0 then up = up + 1
          elseif pct < 0 then down = down + 1
          else flat = flat + 1 end
        end
      end
    end
    if kind == "stock" then
      breadth = { up = up, down = down, flat = flat }
    end
  end

  local function load(fnName, params, kind)
    local rows, err = stock.api(fnName, params)
    if not rows then
      failures[#failures + 1] = { fn = fnName, error = err }
      return
    end
    fetched = fetched + 1
    merge(rows, kind)
  end

  local hasStock, hasEtf = false, false
  for _, code in ipairs(symbols) do
    if not stock.isIndexCode(code) then
      if stock.isEtfCode(code) then hasEtf = true else hasStock = true end
    end
  end

  if hasStock then load("stock_zh_a_spot_sina", nil, "stock") end
  if hasEtf then load("fund_etf_category_sina", { symbol = "ETF基金" }, "etf") end
  load("index_zh_spot_sina", nil, "index")

  for _, code in ipairs(symbols) do
    local key = stock.lookupKey(code)
    local q = lookup[key]
    if q == nil and not stock.isIndexCode(code) then
      local prefixed = bareIndex[stock.normalizeCode(code)]
      if prefixed then q = lookup[prefixed] end
    end
    if q then quotes[#quotes + 1] = q end
  end

  st.quotes = quotes
  st.overview = stock.buildOverview(lookup)
  st.breadth = breadth
  st.failures = failures
  st.at = os.time()

  pcall(function()
    clientStore.set("stock.snapshot", {
      at = st.at,
      quotes = quotes,
      overview = st.overview,
      breadth = breadth,
    })
  end)

  event.dispatch("stock:refreshed", {})

  if fetched == 0 then
    editor.flashNotification("刷新失败：" .. (failures[1] and failures[1].error or "未知错误"), "error")
  elseif #failures > 0 then
    editor.flashNotification(
      string.format("部分数据未更新：%s（已更新 %d 只自选）", failures[1].fn, #quotes),
      "warning"
    )
  else
    editor.flashNotification(string.format("已更新 %d 只自选", #quotes))
  end
end
```


## 视图与命令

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


## 样式

```space-style
.stock-panel {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
  padding: 0.25rem 0;
}

.stock-header {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.5rem 0.75rem;
}

.stock-chip {
  padding: 0.05rem 0.45rem;
  border: 1px solid var(--ui-border-color, #d0d0d0);
  border-radius: 999px;
  font-size: 0.8em;
}

.stock-muted {
  opacity: 0.65;
  font-size: 0.9em;
}

.stock-total {
  margin-left: auto;
  font-variant-numeric: tabular-nums;
}

.stock-up { color: #d64545; }
.stock-down { color: #2f9e5f; }
.stock-flat { opacity: 0.75; }

html[data-sb-scheme="dark"] .stock-up { color: #f27272; }
html[data-sb-scheme="dark"] .stock-down { color: #4ec97a; }

.stock-overview {
  display: flex;
  flex-direction: column;
  gap: 0.4rem;
}

.stock-card-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(7.5rem, 1fr));
  gap: 0.4rem;
}

.stock-card {
  border: 1px solid var(--ui-border-color, #e0e0e0);
  border-radius: 6px;
  padding: 0.4rem 0.5rem;
  font-variant-numeric: tabular-nums;
}

.stock-card-name {
  font-size: 0.8em;
  opacity: 0.75;
}

.stock-card-price {
  font-size: 1.1em;
  font-weight: 600;
}

.stock-card-pct {
  font-size: 0.85em;
}

.stock-overview-foot {
  display: flex;
  flex-wrap: wrap;
  gap: 0.75rem;
  font-size: 0.85em;
}

.stock-name-cell .stock-name {
  font-weight: 500;
}

.stock-code {
  font-size: 0.75em;
  opacity: 0.6;
  font-variant-numeric: tabular-nums;
}

.stock-pnl {
  font-variant-numeric: tabular-nums;
}

.stock-failures {
  display: flex;
  flex-direction: column;
  gap: 0.2rem;
  font-size: 0.85em;
}

.stock-failure {
  color: #d64545;
}

.stock-log {
  font-size: 0.8em;
}

.stock-log-line {
  font-family: var(--font-mono, monospace);
  white-space: pre-wrap;
}

.stock-log-ok { opacity: 0.7; }
.stock-log-fail { color: #d64545; }
```
