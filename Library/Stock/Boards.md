---
name: Library/Stock/Boards
tags: meta/library
description: A 股自选行情的板块面板（行业 / 概念 + 成分股），由 Library/Stock 引用。
---

# 板块行情

```space-lua
-- priority: 9
stock = stock or {}

local function kindLabel(kind)
  return kind == "concept" and "概念" or "行业"
end

local function cacheKey(kind)
  return "boards:" .. kind
end

function stock.openBoards(kind)
  stock.boardKind = kind or stock.boardKind or "industry"
  view.open("stock.boards")
end

local function loadBoards(kind)
  stock.load(cacheKey(kind), function()
    return stock.fetchBoards(kind)
  end)
end

local function openCons(kind, name)
  stock.boardTarget = { kind = kind, name = name }
  stock.load("boardcons", function()
    return stock.fetchBoardCons(kind, name)
  end)
  view.open("stock.boardcons")
end

local function pctSpan(pct)
  return dom.span { class = stock.trendClass(pct), stock.fmtPct(pct) }
end

local function boardTable(rows, kind)
  return stock.ui.table(rows, {
    { label = "板块", attribute = "name", sortable = true, filter = true,
      width = "minmax(8rem, 1.4fr)",
      render = function(o)
        return dom.span {
          class = "stock-link",
          onclick = function() openCons(kind, o.name) end,
          o.name,
        }
      end },
    { label = "涨跌幅", value = function(o) return o.changePct end, sortable = true,
      render = function(o) return pctSpan(o.changePct) end },
    { label = "板块指数", value = function(o) return o.price end, sortable = true,
      render = function(o) return stock.fmtPrice(o.price) end },
    { label = "领涨股", attribute = "leadStock", sortable = true,
      render = function(o)
        if o.leadStock == "" then return stock.ui.muted("-") end
        return dom.div {
          dom.span { o.leadStock },
          dom.div { class = "stock-code", stock.fmtPct(o.leadStockPct) },
        }
      end },
    { label = "涨跌家数", value = function(o) return o.upCount end, sortable = true,
      render = function(o)
        if (o.upCount or 0) == 0 and (o.downCount or 0) == 0 then
          return stock.ui.muted("-")
        end
        return dom.span {
          dom.span { class = "stock-up", "↑" .. tostring(o.upCount) },
          dom.span { class = "stock-muted", " / " },
          dom.span { class = "stock-down", "↓" .. tostring(o.downCount) },
        }
      end },
  }, {
    stateKey = "stock-boards-" .. kind,
    empty = "点刷新加载" .. kindLabel(kind) .. "板块",
    actions = {
      { label = "成分股", icon = "list", run = function(o) openCons(kind, o.name) end },
    },
  })
end

local function boardsBody()
  local kind = stock.boardKind or "industry"
  local key = cacheKey(kind)
  local rows = stock.cached(key)
  local entry = stock.data[key] or {}

  local kindButtons = {}
  for _, item in ipairs({ { "industry", "行业" }, { "concept", "概念" } }) do
    local active = kind == item[1]
    kindButtons[#kindButtons + 1] = dom.span {
      class = active and "stock-tab stock-tab-active" or "stock-tab",
      onclick = function()
        stock.boardKind = item[1]
        event.dispatch("stock:data", key)
        if not stock.cached(cacheKey(item[1])) then
          loadBoards(item[1])
        end
      end,
      item[2],
    }
  end

  local parts = {
    stock.ui.switcher(),
    dom.div {
      class = "stock-toolbar",
      dom.div { class = "stock-tabs", kindButtons },
      stock.ui.btn("刷新", function() loadBoards(kind) end),
      dom.span {
        class = "stock-muted",
        entry.at and os.date("%m-%d %H:%M", entry.at) or "未加载",
      },
    },
    entry.error and dom.div { class = "stock-failure", entry.error } or nil,
    rows and boardTable(rows, kind) or stock.ui.empty("还没有加载" .. kindLabel(kind) .. "板块"),
  }
  return widget.html(dom.div({ class = "stock-panel", stock.ui.compact(parts) }))
end

view.define {
  name = "stock.boards",
  title = "板块行情",
  command = "Stock: 板块行情",
  dock = "rhs",
  supportedDocks = { "rhs", "lhs", "bhs", "modal" },
  widget = widget.new {
    display = "block",
    refreshOn = { "stock:data" },
    content = boardsBody,
  },
}

-- ------------------------------------------------------------------ 成分股

local function consTable(rows)
  return stock.ui.table(rows, {
    { label = "名称", attribute = "name", sortable = true, filter = true,
      render = function(o)
        return dom.div {
          dom.div { class = "stock-name", o.name },
          dom.div { class = "stock-code", o.code },
        }
      end },
    { label = "最新", value = function(o) return o.price end, sortable = true,
      render = function(o) return stock.fmtPrice(o.price) end },
    { label = "涨跌幅", value = function(o) return o.changePct end, sortable = true,
      render = function(o) return pctSpan(o.changePct) end },
    { label = "换手率", value = function(o) return o.turnover end, sortable = true,
      render = function(o) return stock.trimNum(o.turnover) .. "%" end },
  }, {
    stateKey = "stock-boardcons",
    empty = "点刷新加载成分股",
    actions = {
      { label = "加自选", icon = "plus", run = function(o)
        if stock.addSymbol(o.code) then
          editor.flashNotification("已添加 " .. o.name .. " 到自选")
        else
          editor.flashNotification(o.name .. " 已在自选中", "warning")
        end
      end },
    },
  })
end

view.define {
  name = "stock.boardcons",
  title = "板块成分股",
  dock = "rhs",
  supportedDocks = { "rhs", "lhs", "bhs", "modal" },
  widget = widget.new {
    display = "block",
    refreshOn = { "stock:data" },
    content = function()
      local target = stock.boardTarget or {}
      local entry = stock.data["boardcons"] or {}
      local rows = entry.value
      local parts = {
        dom.div {
          class = "stock-toolbar",
          dom.span { class = "stock-section-title", target.name or "" },
          stock.ui.muted(kindLabel(target.kind or "industry") .. "板块"),
          stock.ui.btn("刷新", function()
            stock.load("boardcons", function()
              return stock.fetchBoardCons(target.kind or "industry", target.name or "")
            end)
          end),
        },
        entry.error and dom.div { class = "stock-failure", entry.error } or nil,
        rows and consTable(rows) or stock.ui.empty("点刷新加载成分股"),
      }
      return widget.html(dom.div({ class = "stock-panel", stock.ui.compact(parts) }))
    end,
  },
}
```
