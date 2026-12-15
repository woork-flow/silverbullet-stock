---
name: Library/Stock/Global
tags: meta/library
description: A 股自选行情的全球市场（全球指数、港股、期货、上金所黄金），由 Library/Stock 引用。
---

# 全球市场

```space-lua
-- priority: 4
stock = stock or {}

function stock.loadGlobalIndices()
  stock.load("global:idx", function() return stock.fetchGlobalIndices() end)
end

function stock.loadHkIndices()
  stock.load("global:hk", function() return stock.fetchHkIndices() end)
end

function stock.loadFutures()
  stock.load("global:fut", function() return stock.fetchFutures() end)
end

function stock.loadMetals()
  stock.load("global:metal", function() return stock.fetchMetals() end)
end

local function pctSpan(pct)
  return dom.span { class = stock.trendClass(pct), stock.fmtPct(pct) }
end

local function baseColumns()
  return {
    { label = "名称", attribute = "name", sortable = true, filter = true,
      width = "minmax(9rem, 1.4fr)" },
    { label = "最新", value = function(o) return o.price end, sortable = true,
      render = function(o) return stock.fmtPrice(o.price) end },
    { label = "涨跌幅", value = function(o) return o.changePct end, sortable = true,
      render = function(o) return pctSpan(o.changePct) end },
  }
end

local function indexTable(rows, withDate)
  local columns = baseColumns()
  columns[#columns + 1] = {
    label = withDate and "数据日期" or "昨收",
    value = function(o) return withDate and nil or o.prevClose end,
    render = function(o)
      if withDate then return o.date end
      return o.prevClose and stock.fmtPrice(o.prevClose) or stock.ui.muted("-")
    end,
  }
  return stock.ui.table(rows, columns, {
    stateKey = withDate and "stock-global-idx" or "stock-global-hk",
    empty = "点刷新加载",
  })
end

local function futuresTable(rows)
  local columns = baseColumns()
  columns[#columns + 1] = {
    label = "昨结",
    value = function(o) return o.prevClose end,
    sortable = true,
    render = function(o)
      return o.prevClose and stock.fmtPrice(o.prevClose) or stock.ui.muted("-")
    end,
  }
  columns[#columns + 1] = { label = "交易所", attribute = "exchange", sortable = true, filter = true }
  columns[#columns + 1] = { label = "时间", attribute = "time" }
  return stock.ui.table(rows, columns, {
    stateKey = "stock-global-futures",
    empty = "点刷新加载",
    limit = 300,
  })
end

local function metalsGrid(rows)
  local cards = {}
  for _, item in ipairs(rows) do
    cards[#cards + 1] = dom.div {
      class = "stock-card",
      dom.div { class = "stock-card-name", item.name },
      dom.div {
        class = "stock-card-price " .. (item.changePct and stock.trendClass(item.changePct) or ""),
        stock.fmtPrice(item.price),
      },
      item.changePct and dom.div {
        class = stock.trendClass(item.changePct),
        stock.fmtPct(item.changePct),
      } or stock.ui.muted("无昨收"),
      stock.ui.sparkline(item.intraday, { width = 160, height = 34 }),
      dom.div { class = "stock-card-source", item.time },
    }
  end
  return dom.div { class = "stock-card-grid", cards }
end

local function section(key, title, meta, loadFn, bodyFn)
  local entry = stock.data[key] or {}
  local content
  if entry.error then
    content = dom.div { class = "stock-failure", entry.error }
  elseif entry.value then
    content = bodyFn(entry.value)
  else
    content = stock.ui.empty("点刷新加载")
  end
  return stock.ui.section(title, content, {
    meta = entry.at and os.date("%m-%d %H:%M", entry.at) or meta,
    buttons = { stock.ui.btn("刷新", loadFn) },
  })
end

view.define {
  name = "stock.global",
  title = "全球市场",
  command = "Stock: 全球市场",
  dock = "rhs",
  supportedDocks = { "rhs", "lhs", "bhs", "modal" },
  widget = widget.new {
    display = "block",
    refreshOn = { "stock:data" },
    content = function()
      local parts = {
        stock.ui.switcher(),
        dom.div {
          class = "stock-toolbar",
          stock.ui.muted("各分区独立刷新；全球指数是最近一个交易日的收盘价，不是盘中实时"),
        },
        section("global:idx", "全球指数", "收盘价", stock.loadGlobalIndices,
          function(rows) return indexTable(rows.quotes or {}, true) end),
        section("global:hk", "港股指数", nil, stock.loadHkIndices,
          function(rows) return indexTable(rows, false) end),
        section("global:fut", "期货", "国内主力连续 + 外盘", stock.loadFutures,
          function(rows) return futuresTable(rows) end),
        section("global:metal", "上海黄金交易所", nil, stock.loadMetals,
          function(rows) return metalsGrid(rows) end),
      }
      return widget.html(dom.div({ class = "stock-panel", stock.ui.compact(parts) }))
    end,
  },
}
```
