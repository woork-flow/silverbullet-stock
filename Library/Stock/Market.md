---
name: Library/Stock/Market
tags: meta/library
description: A 股自选行情的涨停池、人气榜与龙虎榜，由 Library/Stock 引用。
---

# 涨停 / 人气 / 龙虎榜

```space-lua
-- priority: 8
stock = stock or {}

local function pctSpan(pct)
  return dom.span { class = stock.trendClass(pct), stock.fmtPct(pct) }
end

local function watchAction()
  return { label = "加自选", icon = "plus", run = function(o)
    if stock.addSymbol(o.code) then
      editor.flashNotification("已添加 " .. (o.name or o.code) .. " 到自选")
    else
      editor.flashNotification((o.name or o.code) .. " 已在自选中", "warning")
    end
  end }
end

local function detailAction()
  return { label = "详情", icon = "search", run = function(o)
    if stock.openDetail then
      stock.openDetail(o.code)
    else
      editor.flashNotification("详情面板未加载", "warning")
    end
  end }
end

local function toolbar(key, onRefresh, extra)
  local entry = stock.data[key] or {}
  local parts = {
    stock.ui.btn("刷新", onRefresh),
    dom.span {
      class = "stock-muted",
      entry.at and os.date("%m-%d %H:%M", entry.at) or "未加载",
    },
    extra,
  }
  return dom.div { class = "stock-toolbar", parts }
end

-- ------------------------------------------------------------------ 涨停池

function stock.loadLimitUp()
  stock.load("limitup", function() return stock.fetchLimitUp(6) end)
end

local function limitTable(data)
  local rows = data.rows
  return stock.ui.table(rows, {
    { label = "名称", attribute = "name", sortable = true, filter = true,
      width = "minmax(9rem, 1.4fr)",
      render = function(o)
        return dom.div {
          dom.div { class = "stock-name", o.name },
          dom.div { class = "stock-code", o.code },
        }
      end },
    { label = "连板", value = function(o) return o.limitCount end, sortable = true,
      render = function(o)
        return dom.span {
          class = o.limitCount >= 3 and "stock-hot" or "",
          tostring(o.limitCount) .. " 板",
        }
      end },
    { label = "涨跌幅", value = function(o) return o.changePct end, sortable = true,
      render = function(o) return pctSpan(o.changePct) end },
    { label = "封板资金", value = function(o) return o.sealAmount end, sortable = true,
      render = function(o) return stock.fmtAmount(o.sealAmount) end },
    { label = "首次封板", attribute = "firstSealTime", sortable = true },
    { label = "炸板", value = function(o) return o.breakCount end, sortable = true,
      render = function(o)
        if o.breakCount == 0 then return stock.ui.muted("-") end
        return tostring(o.breakCount) .. " 次"
      end },
    { label = "行业", attribute = "industry", sortable = true, filter = true },
  }, {
    stateKey = "stock-limitup",
    empty = "点刷新加载涨停池",
    actions = { detailAction(), watchAction() },
  })
end

view.define {
  name = "stock.limitup",
  title = "涨停池",
  command = "Stock: 涨停池",
  dock = "rhs",
  supportedDocks = { "rhs", "lhs", "bhs", "modal" },
  widget = widget.new {
    display = "block",
    refreshOn = { "stock:data" },
    content = function()
      local entry = stock.data["limitup"] or {}
      local data = entry.value
      local extra = nil
      if data then
        local maxBoard = 0
        for _, row in ipairs(data.rows) do
          if row.limitCount > maxBoard then maxBoard = row.limitCount end
        end
        extra = dom.span {
          class = "stock-muted",
          string.format("%s · 涨停 %d 家 · 最高 %d 板", data.date, #data.rows, maxBoard),
        }
      end
      local parts = {
        stock.ui.switcher(),
        toolbar("limitup", stock.loadLimitUp, extra),
        entry.error and dom.div { class = "stock-failure", entry.error } or nil,
        data and limitTable(data) or stock.ui.empty("还没有加载涨停池"),
      }
      return widget.html(dom.div({ class = "stock-panel", stock.ui.compact(parts) }))
    end,
  },
}

-- ------------------------------------------------------------------ 人气榜

function stock.loadHotRank()
  stock.load("hotrank", function() return stock.fetchHotRank() end)
end

local function hotTable(rows)
  return stock.ui.table(rows, {
    { label = "排名", value = function(o) return o.rank end, sortable = true,
      width = "4rem",
      render = function(o)
        local cls = o.rank <= 3 and "stock-hot" or ""
        return dom.span { class = cls, tostring(o.rank) }
      end },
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
  }, {
    stateKey = "stock-hotrank",
    empty = "点刷新加载人气榜",
    actions = { detailAction(), watchAction() },
  })
end

view.define {
  name = "stock.hotrank",
  title = "人气榜",
  command = "Stock: 人气榜",
  dock = "rhs",
  supportedDocks = { "rhs", "lhs", "bhs", "modal" },
  widget = widget.new {
    display = "block",
    refreshOn = { "stock:data" },
    content = function()
      local entry = stock.data["hotrank"] or {}
      local rows = entry.value
      local parts = {
        stock.ui.switcher(),
        toolbar("hotrank", stock.loadHotRank, nil),
        entry.error and dom.div { class = "stock-failure", entry.error } or nil,
        rows and hotTable(rows) or stock.ui.empty("还没有加载人气榜"),
      }
      return widget.html(dom.div({ class = "stock-panel", stock.ui.compact(parts) }))
    end,
  },
}

-- ------------------------------------------------------------------ 龙虎榜

function stock.loadDragonTiger()
  stock.load("lhb", function() return stock.fetchDragonTiger(10) end)
end

local function lhbTable(rows)
  return stock.ui.table(rows, {
    { label = "上榜日", attribute = "date", sortable = true, filter = true,
      width = "minmax(6rem, auto)" },
    { label = "名称", attribute = "name", sortable = true, filter = true,
      render = function(o)
        return dom.div {
          dom.div { class = "stock-name", o.name },
          dom.div { class = "stock-code", o.code },
        }
      end },
    { label = "净买额", value = function(o) return o.netBuy end, sortable = true,
      render = function(o)
        return dom.span {
          class = o.netBuy >= 0 and "stock-up" or "stock-down",
          stock.fmtSignedNum(o.netBuy, 0),
        }
      end },
    { label = "涨跌幅", value = function(o) return o.changePct end, sortable = true,
      render = function(o) return pctSpan(o.changePct) end },
    { label = "换手率", value = function(o) return o.turnover end, sortable = true,
      render = function(o) return stock.trimNum(o.turnover) .. "%" end },
    { label = "上榜原因", attribute = "listReason", sortable = true, filter = true,
      width = "minmax(12rem, 2fr)",
      render = function(o)
        return dom.div {
          dom.div { o.listReason ~= "" and o.listReason or "-" },
          o.reason ~= "" and dom.div {
            class = "stock-code", title = o.reason, o.reason,
          } or nil,
        }
      end },
  }, {
    stateKey = "stock-lhb",
    empty = "点刷新加载近 10 天龙虎榜",
    actions = { detailAction(), watchAction() },
  })
end

view.define {
  name = "stock.lhb",
  title = "龙虎榜",
  command = "Stock: 龙虎榜",
  dock = "rhs",
  supportedDocks = { "rhs", "lhs", "bhs", "modal" },
  widget = widget.new {
    display = "block",
    refreshOn = { "stock:data" },
    content = function()
      local entry = stock.data["lhb"] or {}
      local rows = entry.value
      local parts = {
        stock.ui.switcher(),
        toolbar("lhb", stock.loadDragonTiger,
          rows and dom.span { class = "stock-muted", string.format("近 10 天 · %d 条", #rows) } or nil),
        entry.error and dom.div { class = "stock-failure", entry.error } or nil,
        rows and lhbTable(rows) or stock.ui.empty("还没有加载龙虎榜"),
      }
      return widget.html(dom.div({ class = "stock-panel", stock.ui.compact(parts) }))
    end,
  },
}
```
