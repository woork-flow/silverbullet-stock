---
name: Library/Stock/News
tags: meta/library
description: A 股自选行情的财联社快讯、新闻联播与财经日历，由 Library/Stock 引用。
---

# 快讯与日历

```space-lua
-- priority: 7
stock = stock or {}

-- ------------------------------------------------------------------ 快讯

function stock.loadTelegraph()
  stock.load("news:cls", function() return stock.fetchTelegraph() end)
end

function stock.loadCctv(date)
  stock.cctvDate = date or stock.dateOffset(0)
  stock.load("news:cctv", function() return stock.fetchCctv(stock.cctvDate) end)
end

local function collapse(summary, body)
  return dom.details {
    class = "stock-news-item",
    dom.summary { summary },
    dom.div { class = "stock-news-body", body },
  }
end

local function telegraphList(rows)
  local items = {}
  for _, item in ipairs(rows) do
    local head = item.title ~= "" and item.title or stock.ui.muted("快讯")
    items[#items + 1] = collapse(
      dom.span {
        dom.span { class = "stock-news-time", item.time ~= "" and item.time or item.date },
        dom.span { head },
      },
      item.content
    )
  end
  return dom.div { class = "stock-news", items }
end

local function cctvList(rows)
  local items = {}
  for _, item in ipairs(rows) do
    items[#items + 1] = collapse(dom.span { item.title }, item.content)
  end
  return dom.div { class = "stock-news", items }
end

local function newsBody()
  local cls = stock.data["news:cls"] or {}
  local cctv = stock.data["news:cctv"] or {}
  local dateText = stock.cctvDate and (stock.cctvDate:sub(1, 4) .. "-" .. stock.cctvDate:sub(5, 6) .. "-" .. stock.cctvDate:sub(7, 8)) or ""

  local parts = {
    stock.ui.switcher(),
    stock.ui.section("财联社电报", cls.value and telegraphList(cls.value) or stock.ui.empty("点刷新加载快讯"), {
      meta = cls.at and os.date("%m-%d %H:%M", cls.at) or nil,
      buttons = { stock.ui.btn("刷新", stock.loadTelegraph) },
    }),
    cls.error and dom.div { class = "stock-failure", cls.error } or nil,
    stock.ui.section("新闻联播" .. (dateText ~= "" and (" · " .. dateText) or ""),
      cctv.value and cctvList(cctv.value) or stock.ui.empty("选择日期后加载"), {
        buttons = {
          stock.ui.btn(cctv.at and "换一天" or "选择日期", function()
            local raw = editor.prompt("日期 YYYYMMDD", stock.cctvDate or stock.dateOffset(0))
            if raw and raw:match("^%d%d%d%d%d%d%d%d$") then
              stock.loadCctv(raw)
            elseif raw then
              editor.flashNotification("日期格式应为 YYYYMMDD", "error")
            end
          end),
          stock.ui.btn("刷新", function()
            if stock.cctvDate then stock.loadCctv(stock.cctvDate) end
          end),
        },
      }),
    cctv.error and dom.div { class = "stock-failure", cctv.error } or nil,
  }
  return widget.html(dom.div({ class = "stock-panel", stock.ui.compact(parts) }))
end

view.define {
  name = "stock.news",
  title = "快讯",
  command = "Stock: 快讯",
  dock = "rhs",
  supportedDocks = { "rhs", "lhs", "bhs", "modal" },
  widget = widget.new {
    display = "block",
    refreshOn = { "stock:data" },
    content = newsBody,
  },
}

-- ------------------------------------------------------------------ 财经日历

function stock.loadCalendar()
  stock.load("calendar", function() return stock.fetchCalendar(2, 7) end)
end

local function stars(importance)
  local n = math.max(1, math.min(3, importance or 1))
  return string.rep("★", n)
end

local function calendarTable(rows)
  local filterImportant = stock.calendarImportantOnly == true
  local list = {}
  for _, item in ipairs(rows) do
    if not filterImportant or (item.importance or 0) >= 2 then
      list[#list + 1] = item
    end
  end
  return stock.ui.table(list, {
    { label = "日期", attribute = "date", sortable = true, filter = true },
    { label = "时间", attribute = "time", sortable = true },
    { label = "地区", attribute = "region", sortable = true, filter = true },
    { label = "事件", attribute = "event", sortable = true, filter = true,
      width = "minmax(16rem, 3fr)" },
    { label = "重要性", value = function(o) return o.importance end, sortable = true,
      render = function(o)
        return dom.span {
          class = (o.importance or 0) >= 2 and "stock-star-hot" or "stock-star",
          stars(o.importance),
        }
      end },
    { label = "公布 / 预期 / 前值", value = function(o) return o.actual end, sortable = true,
      render = function(o)
        local function fmt(v) return v ~= nil and stock.trimNum(v) or "-" end
        return dom.span {
          class = "stock-nums",
          fmt(o.actual) .. " / " .. fmt(o.forecast) .. " / " .. fmt(o.previous),
        }
      end },
  }, {
    stateKey = "stock-calendar",
    empty = "点刷新加载日历",
  })
end

view.define {
  name = "stock.calendar",
  title = "财经日历",
  command = "Stock: 财经日历",
  dock = "rhs",
  supportedDocks = { "rhs", "lhs", "bhs", "modal" },
  widget = widget.new {
    display = "block",
    refreshOn = { "stock:data" },
    content = function()
      local entry = stock.data["calendar"] or {}
      local rows = entry.value
      local toggleLabel = stock.calendarImportantOnly and "仅看重要 ✓" or "仅看重要"
      local parts = {
        stock.ui.switcher(),
        dom.div {
          class = "stock-toolbar",
          stock.ui.btn("刷新", stock.loadCalendar),
          dom.span {
            class = "stock-tab",
            onclick = function()
              stock.calendarImportantOnly = not stock.calendarImportantOnly
              event.dispatch("stock:data", "calendar")
            end,
            toggleLabel,
          },
          dom.span {
            class = "stock-muted",
            entry.at and os.date("%m-%d %H:%M", entry.at) or "未加载",
          },
        },
        entry.error and dom.div { class = "stock-failure", entry.error } or nil,
        rows and calendarTable(rows) or stock.ui.empty("还没有加载财经日历"),
      }
      return widget.html(dom.div({ class = "stock-panel", stock.ui.compact(parts) }))
    end,
  },
}
```
