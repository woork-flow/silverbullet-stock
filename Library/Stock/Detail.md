---
name: Library/Stock/Detail
tags: meta/library
description: A 股自选行情的个股详情（K 线、资金流向、新闻、估值与财务摘要），由 Library/Stock 引用。
---

# 个股详情

```space-lua
-- priority: 6
stock = stock or {}

function stock.openDetail(code, name)
  stock.detail = { code = stock.lookupKey(code), name = name }
  view.open("stock.detail")
end

local function target()
  return stock.detail or {}
end

local function detailCode()
  return target().code or ""
end

local function isStock(code)
  return code ~= "" and not stock.isIndexCode(code) and not stock.isEtfCode(code)
end

local function detailKey(kind)
  return kind .. ":" .. detailCode()
end

local function loadCandles()
  local code = detailCode()
  if code == "" then return end
  stock.load(detailKey("candles"), function() return stock.fetchCandles(code, 120) end)
end

local function loadFlow()
  local code = detailCode()
  if not isStock(code) then
    editor.flashNotification("ETF 与指数没有个股资金流向数据", "warning")
    return
  end
  stock.load(detailKey("flow"), function() return stock.fetchFundFlow(code) end)
end

local function loadNews()
  local code = detailCode()
  if not isStock(code) then
    editor.flashNotification("ETF 与指数没有个股新闻", "warning")
    return
  end
  stock.load(detailKey("news"), function() return stock.fetchStockNews(code) end)
end

local function loadValuation()
  local code = detailCode()
  if not isStock(code) then return end
  stock.load(detailKey("pe"), function() return stock.fetchValuation(code, "市盈率(TTM)") end)
  stock.load(detailKey("pb"), function() return stock.fetchValuation(code, "市净率") end)
end

local function loadFinancial()
  local code = detailCode()
  if not isStock(code) then return end
  stock.load(detailKey("fin"), function() return stock.fetchFinancial(code) end)
end

function stock.loadDetailAll()
  if detailCode() == "" then return end
  loadCandles()
  loadFlow()
  loadNews()
  loadValuation()
  loadFinancial()
  editor.flashNotification("详情已加载")
end

local function entry(kind)
  return stock.data[detailKey(kind)] or {}
end

local function loadButton(label, fn)
  return stock.ui.btn(label, fn)
end

-- ------------------------------------------------------------------ 概览

local function overview()
  local code = detailCode()
  local name = target().name
  local quote = stock.quoteByCode(code)
  local pos = stock.positions()[code]
  local price = quote and quote.price or nil
  local stats = stock.positionStats(pos, price, quote and quote.prevClose or nil)

  local lines = {}
  if quote then
    lines[#lines + 1] = dom.div {
      class = "stock-detail-price",
      dom.span { class = stock.trendClass(quote.changePct), stock.fmtPrice(quote.price) },
      dom.span {
        class = stock.trendClass(quote.changePct),
        " " .. stock.fmtSignedNum(quote.change) .. "  " .. stock.fmtPct(quote.changePct),
      },
    }
    lines[#lines + 1] = dom.div {
      class = "stock-detail-meta",
      "今开 " .. stock.fmtPrice(quote.open),
      "昨收 " .. stock.fmtPrice(quote.prevClose),
      "最高 " .. stock.fmtPrice(quote.high),
      "最低 " .. stock.fmtPrice(quote.low),
      "成交额 " .. stock.fmtAmount(quote.amount),
    }
  else
    lines[#lines + 1] = stock.ui.muted("行情未刷新，先刷新自选行情可看到概览")
  end

  if stats then
    lines[#lines + 1] = dom.div {
      class = "stock-detail-meta",
      "持仓 " .. stock.fmtShares(stats.shares) .. " 股",
      "成本 " .. stock.fmtPrice(stats.cost),
      dom.span {
        class = stock.trendClass(stats.profit),
        "浮动盈亏 " .. stock.fmtSignedNum(stats.profit) .. "（" .. stock.fmtPct(stats.profitPct) .. "）",
      },
    }
  end

  return stock.ui.section(name or code, dom.div { class = "stock-detail", lines }, {
    meta = code,
    buttons = { loadButton("加载全部", stock.loadDetailAll) },
  })
end

-- ------------------------------------------------------------------ K 线

local function candlesBody()
  local e = entry("candles")
  if e.error then return dom.div { class = "stock-failure", e.error } end
  local bars = e.value
  if not bars or #bars == 0 then return stock.ui.empty("点刷新加载近 120 交易日 K 线") end
  local last, first = bars[#bars], bars[1]
  local change = (first and first.close > 0) and ((last.close - first.close) / first.close * 100) or 0
  return dom.div {
    stock.ui.candles(bars),
    dom.div {
      class = "stock-detail-meta",
      string.format("%s ~ %s · %d 根 · 区间 %s", first.date, last.date, #bars, stock.fmtPct(change)),
    },
  }
end

-- ------------------------------------------------------------------ 资金流向

local function flowBody()
  local e = entry("flow")
  if e.error then return dom.div { class = "stock-failure", e.error } end
  local rows = e.value
  if not rows or #rows == 0 then return stock.ui.empty("点刷新加载资金流向") end
  local values, last = {}, rows[#rows]
  for i = math.max(1, #rows - 59), #rows do
    values[#values + 1] = rows[i].mainNet
  end
  return dom.div {
    stock.ui.bars(values, { width = 320, height = 60 }),
    dom.div {
      class = "stock-detail-meta",
      "最新 " .. last.date .. " 主力 " .. stock.fmtSignedNum(last.mainNet, 0),
      "超大单 " .. stock.fmtSignedNum(last.superLargeNet, 0),
      "大单 " .. stock.fmtSignedNum(last.largeNet, 0),
    },
  }
end

-- ------------------------------------------------------------------ 新闻

local function newsBody()
  local e = entry("news")
  if e.error then return dom.div { class = "stock-failure", e.error } end
  local rows = e.value
  if not rows then return stock.ui.empty("点刷新加载个股新闻") end
  local items = {}
  for _, item in ipairs(rows) do
    items[#items + 1] = dom.div {
      class = "stock-news-item",
      dom.div {
        class = "stock-news-head",
        item.url ~= "" and dom.a { href = item.url, target = "_blank", item.title } or dom.span { item.title },
      },
      dom.div {
        class = "stock-muted",
        item.source ~= "" and (item.source .. " · ") or "",
        item.publishedAt,
      },
      item.summary ~= "" and dom.div { class = "stock-news-body", item.summary } or nil,
    }
  end
  return dom.div { class = "stock-news", items }
end

-- ------------------------------------------------------------------ 基本面

local function valuationBody()
  local pe, pb = entry("pe"), entry("pb")
  if pe.error and pb.error then
    return dom.div { class = "stock-failure", pe.error or pb.error }
  end
  local parts = {}
  local function line(label, e)
    if not e.value or #e.value == 0 then return end
    local rows = e.value
    local values = {}
    for _, p in ipairs(rows) do values[#values + 1] = p.value end
    parts[#parts + 1] = dom.div {
      class = "stock-valuation",
      dom.div { class = "stock-card-name", label .. "（近一年）" },
      dom.div { class = "stock-card-price", stock.trimNum(rows[#rows].value) },
      stock.ui.sparkline(values, { width = 260, height = 40 }),
      dom.div { class = "stock-muted", rows[1].date .. " ~ " .. rows[#rows].date },
    }
  end
  line("市盈率 TTM", pe)
  line("市净率", pb)
  if #parts == 0 then return stock.ui.empty("点刷新加载估值走势") end
  return dom.div { class = "stock-valuation-grid", parts }
end

local function financialBody()
  local e = entry("fin")
  if e.error then return dom.div { class = "stock-failure", e.error } end
  local rows = e.value
  if not rows or #rows == 0 then return stock.ui.empty("点刷新加载财务摘要") end

  local periods, seen = {}, {}
  for _, row in ipairs(rows) do
    for _, v in ipairs(row.values) do
      if not seen[v.period] then
        seen[v.period] = true
        periods[#periods + 1] = v.period
      end
    end
  end
  table.sort(periods)
  local shown = {}
  for i = math.max(1, #periods - 2), #periods do
    shown[#shown + 1] = periods[i]
  end

  local head = dom.tr { dom.th { "指标" } }
  for _, period in ipairs(shown) do
    head.appendChild(dom.th { period })
  end

  local body = {}
  for i, row in ipairs(rows) do
    if i > 40 then break end
    local byPeriod = {}
    for _, v in ipairs(row.values) do byPeriod[v.period] = v.value end
    local cells = { dom.td { (row.group ~= "" and (row.group .. " · ") or "") .. row.name } }
    for _, period in ipairs(shown) do
      cells[#cells + 1] = dom.td {
        byPeriod[period] ~= nil and stock.trimNum(byPeriod[period]) or "-",
      }
    end
    body[#body + 1] = dom.tr { cells }
  end

  return dom.div {
    class = "stock-fintable-wrap",
    dom.table {
      class = "stock-fintable",
      dom.thead { head },
      dom.tbody { body },
    },
    dom.div { class = "stock-muted", "仅列最近 3 个报告期" },
  }
end

-- ------------------------------------------------------------------ 视图

view.define {
  name = "stock.detail",
  title = "个股详情",
  dock = "rhs",
  supportedDocks = { "rhs", "lhs", "bhs", "modal" },
  widget = widget.new {
    display = "block",
    refreshOn = { "stock:data" },
    content = function()
      local code = detailCode()
      if code == "" then
        return widget.markdownBlock("先运行 **Stock: 刷新自选行情**，再点表格行尾 ⋯ 的 **详情**。")
      end
      local stockOnly = isStock(code)
      local parts = {
        overview(),
        stock.ui.section("K 线", candlesBody(), {
          meta = "近 120 交易日",
          buttons = { loadButton("加载 / 刷新", loadCandles) },
        }),
        stockOnly and stock.ui.section("资金流向", flowBody(), {
          buttons = { loadButton("加载 / 刷新", loadFlow) },
        }) or nil,
        stockOnly and stock.ui.section("个股新闻", newsBody(), {
          buttons = { loadButton("加载 / 刷新", loadNews) },
        }) or nil,
        stockOnly and stock.ui.section("估值走势", valuationBody(), {
          buttons = { loadButton("加载 / 刷新", loadValuation) },
        }) or nil,
        stockOnly and stock.ui.section("财务摘要", financialBody(), {
          buttons = { loadButton("加载 / 刷新", loadFinancial) },
        }) or nil,
      }
      return widget.html(dom.div({ class = "stock-panel stock-detail-panel", stock.ui.compact(parts) }))
    end,
  },
}
```
