---
name: Library/Stock/Macro
tags: meta/library
description: A 股自选行情的宏观速览（大盘资金、利率、物价、景气、增长、货币），由 Library/Stock 引用。
---

# 宏观速览

```space-lua
-- priority: 5
stock = stock or {}

function stock.loadMacro()
  stock.load("macro", function() return stock.fetchMacroCards() end)
end

local function deltaNode(card)
  if card.delta == nil then return nil end
  local sign = card.delta > 0 and "+" or ""
  local cls = card.delta > 0 and "stock-up" or (card.delta < 0 and "stock-down" or "stock-muted")
  return dom.span {
    class = cls,
    sign .. stock.trimNum(card.delta) .. (card.deltaUnit or ""),
  }
end

local function chartNode(card)
  if card.bars then
    return stock.ui.bars(card.bars, { width = 300, height = 54 })
  end
  if card.spark then
    local values = {}
    for _, point in ipairs(card.spark.points) do
      values[#values + 1] = point.value
    end
    return stock.ui.sparkline(values, { width = 160, height = 36 })
  end
  return nil
end

local function cardNode(card)
  return dom.div {
    class = card.wide and "stock-card stock-card-wide" or "stock-card",
    dom.div { class = "stock-card-name", card.label },
    dom.div { class = "stock-card-price", card.value },
    deltaNode(card) and dom.div { class = "stock-card-meta", deltaNode(card) } or nil,
    chartNode(card),
    dom.div {
      class = "stock-card-meta",
      dom.span { class = "stock-muted", card.metaLeft or "" },
      card.metaRight and dom.span { class = "stock-muted", " · " .. card.metaRight } or nil,
    },
    dom.div { class = "stock-card-source", card.source or "" },
  }
end

view.define {
  name = "stock.macro",
  title = "宏观速览",
  command = "Stock: 宏观速览",
  dock = "rhs",
  supportedDocks = { "rhs", "lhs", "bhs", "modal" },
  widget = widget.new {
    display = "block",
    refreshOn = { "stock:data" },
    content = function()
      local entry = stock.data["macro"] or {}
      local data = entry.value

      local cards = {}
      if data then
        for _, card in ipairs(data.cards) do
          cards[#cards + 1] = cardNode(card)
        end
      end

      local errors = {}
      if data then
        for _, err in ipairs(data.errors) do
          errors[#errors + 1] = dom.div { class = "stock-failure", err }
        end
      end

      local parts = {
        stock.ui.switcher(),
        dom.div {
          class = "stock-toolbar",
          stock.ui.btn("刷新", stock.loadMacro),
          dom.span {
            class = "stock-muted",
            entry.at and os.date("%m-%d %H:%M", entry.at) or "未加载",
          },
          dom.span { class = "stock-muted", "首次刷新会依次请求 13 个接口，需要几秒" },
        },
        entry.error and dom.div { class = "stock-failure", entry.error } or nil,
        errors,
        #cards > 0 and dom.div { class = "stock-card-grid stock-card-grid-wide", cards }
          or stock.ui.empty("还没有加载宏观数据"),
      }
      return widget.html(dom.div({ class = "stock-panel", stock.ui.compact(parts) }))
    end,
  },
}
```
