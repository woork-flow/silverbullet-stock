---
name: Library/Stock/Ui
tags: meta/library
description: A 股自选行情的共享 UI 组件（卡片、迷你图、K 线、表格封装），由 Library/Stock 引用。
---

# 共享 UI

面板共用的 DOM 片段与图表。所有图表都是内联 SVG，不依赖第三方脚本。

```space-lua
-- priority: 15
stock = stock or {}
stock.ui = stock.ui or {}

local SVG_NS = "http://www.w3.org/2000/svg"

--- 创建一个 SVG 节点
local function svgEl(tag, attrs)
  local el = js.window.document.createElementNS(SVG_NS, tag)
  for k, v in pairs(attrs or {}) do
    el.setAttribute(k, tostring(v))
  end
  return el
end

local function svgText(node, text, attrs)
  local el = svgEl("text", attrs or {})
  el.appendChild(js.window.document.createTextNode(tostring(text)))
  node.appendChild(el)
  return el
end

stock.ui.svgEl = svgEl

function stock.ui.muted(text)
  return dom.span { class = "stock-muted", text }
end

function stock.ui.btn(label, fn)
  return widgets.button(label, fn)
end

function stock.ui.iconBtn(label, command, args)
  return widgets.commandButton(label, command, args)
end

--- 数值序列的折线图
function stock.ui.sparkline(values, opts)
  opts = opts or {}
  local w = opts.width or 140
  local h = opts.height or 34
  local svg = svgEl("svg", {
    viewBox = "0 0 " .. w .. " " .. h,
    width = "100%",
    height = h,
    preserveAspectRatio = "none",
    class = "stock-spark",
  })
  local pts = {}
  for _, v in ipairs(values or {}) do
    if type(v) == "number" then pts[#pts + 1] = v end
  end
  if #pts == 0 then return svg end
  local minv, maxv = pts[1], pts[1]
  for _, v in ipairs(pts) do
    if v < minv then minv = v end
    if v > maxv then maxv = v end
  end
  if maxv == minv then
    maxv = minv + 1
    minv = minv - 1
  end
  local coords = {}
  local step = #pts > 1 and (w / (#pts - 1)) or w
  for i, v in ipairs(pts) do
    local x = #pts > 1 and (i - 1) * step or 0
    local y = h - ((v - minv) / (maxv - minv)) * h
    coords[#coords + 1] = string.format("%.1f,%.1f", x, y)
  end
  svg.appendChild(svgEl("polyline", {
    points = table.concat(coords, " "),
    class = opts.class or "stock-spark-line",
  }))
  return svg
end

--- 正负柱状图（零轴居中）
function stock.ui.bars(values, opts)
  opts = opts or {}
  local w = opts.width or 240
  local h = opts.height or 44
  local svg = svgEl("svg", {
    viewBox = "0 0 " .. w .. " " .. h,
    width = "100%",
    height = h,
    preserveAspectRatio = "none",
    class = "stock-spark",
  })
  local pts = {}
  for _, v in ipairs(values or {}) do
    if type(v) == "number" then pts[#pts + 1] = v end
  end
  if #pts == 0 then return svg end
  local maxAbs = 1
  for _, v in ipairs(pts) do
    if math.abs(v) > maxAbs then maxAbs = math.abs(v) end
  end
  local zero = h / 2
  local bw = w / #pts
  for i, v in ipairs(pts) do
    local bh = (math.abs(v) / maxAbs) * (h / 2 - 1)
    local y = v >= 0 and (zero - bh) or zero
    svg.appendChild(svgEl("rect", {
      x = (i - 1) * bw,
      y = y,
      width = math.max(1, bw - 1),
      height = math.max(1, bh),
      class = v >= 0 and "stock-bar-up" or "stock-bar-down",
    }))
  end
  return svg
end

--- K 线（蜡烛图），bars: {date, open, close, high, low, volume}
function stock.ui.candles(bars, opts)
  opts = opts or {}
  local n = #(bars or {})
  if n == 0 then
    return dom.div { class = "stock-muted", "暂无 K 线数据" }
  end
  local w, h = 720, 240
  local padL, padR, padT, padB = 6, 6, 12, 22
  local minLow, maxHigh = bars[1].low, bars[1].high
  for _, b in ipairs(bars) do
    if b.low < minLow then minLow = b.low end
    if b.high > maxHigh then maxHigh = b.high end
  end
  if maxHigh <= minLow then maxHigh = minLow + 1 end
  local plotW = w - padL - padR
  local plotH = h - padT - padB
  local step = plotW / n
  local bodyW = math.max(1, step * 0.62)
  local svg = svgEl("svg", {
    viewBox = "0 0 " .. w .. " " .. h,
    width = "100%",
    class = "stock-candles",
    preserveAspectRatio = "none",
  })
  local function y(v)
    return padT + plotH * (maxHigh - v) / (maxHigh - minLow)
  end
  for i, b in ipairs(bars) do
    local cx = padL + step * (i - 0.5)
    local cls = b.close >= b.open and "stock-candle-up" or "stock-candle-down"
    svg.appendChild(svgEl("line", {
      x1 = cx, x2 = cx, y1 = y(b.high), y2 = y(b.low), class = cls,
    }))
    local top = y(math.max(b.open, b.close))
    local bottom = y(math.min(b.open, b.close))
    svg.appendChild(svgEl("rect", {
      x = cx - bodyW / 2,
      y = top,
      width = bodyW,
      height = math.max(1, bottom - top),
      class = cls,
    }))
  end
  svgText(svg, string.format("%.2f", maxHigh), {
    x = w - padR, y = padT + 8, class = "stock-axis", ["text-anchor"] = "end",
  })
  svgText(svg, string.format("%.2f", minLow), {
    x = w - padR, y = padT + plotH - 2, class = "stock-axis", ["text-anchor"] = "end",
  })
  svgText(svg, bars[1].date or "", {
    x = padL, y = h - 6, class = "stock-axis",
  })
  svgText(svg, bars[n].date or "", {
    x = w - padR, y = h - 6, class = "stock-axis", ["text-anchor"] = "end",
  })
  return svg
end

--- 指标卡片
function stock.ui.card(opts)
  local head = dom.div {
    class = "stock-card",
    dom.div { class = "stock-card-name", opts.label or "" },
    dom.div {
      class = "stock-card-price " .. (opts.trendClass or ""),
      opts.value or "-",
    },
  }
  local meta = {}
  if opts.metaLeft then meta[#meta + 1] = dom.span { class = "stock-muted", opts.metaLeft } end
  if opts.metaRight then meta[#meta + 1] = dom.span { class = "stock-muted", opts.metaRight } end
  if #meta > 0 then
    head.appendChild(dom.div { class = "stock-card-meta", meta })
  end
  if opts.chart then head.appendChild(opts.chart) end
  if opts.source then
    head.appendChild(dom.div { class = "stock-card-source", opts.source })
  end
  return head
end

--- 把带空洞的子节点列表压紧。
--- dom 的 appendChild 用 ipairs 遍历子表，遇 nil 会截断后续节点，
--- 所以面板根节点的 children 必须先过滤掉 nil/false。
function stock.ui.compact(list)
  local keys = {}
  for key in pairs(list or {}) do
    if type(key) == "number" then keys[#keys + 1] = key end
  end
  table.sort(keys)
  local out = {}
  for _, key in ipairs(keys) do
    local value = list[key]
    if value ~= nil and value ~= false then out[#out + 1] = value end
  end
  return out
end

--- 分节容器
function stock.ui.section(title, body, opts)
  opts = opts or {}
  local head = dom.div {
    class = "stock-section-head",
    dom.span { class = "stock-section-title", title },
    opts.meta and dom.span { class = "stock-muted", opts.meta } or nil,
    opts.buttons and dom.span { class = "stock-actions", opts.buttons } or nil,
  }
  return dom.div { class = "stock-section", head, body }
end

function stock.ui.empty(text)
  return dom.div { class = "stock-empty", text or "还没有数据，点刷新获取" }
end

-- ---- 表格 ----
-- 不依赖 widgets.table（较老/较新的 SilverBullet 版本里可能没有），
-- 自己用 dom 渲染，支持点表头排序、筛选和行操作。

stock.tableState = stock.tableState or {}

local function tableState(key)
  local name = key or "default"
  local state = stock.tableState[name]
  if not state then
    state = { dir = 1, query = "" }
    stock.tableState[name] = state
  end
  return state
end

local function cellValue(col, row)
  if col.value then return col.value(row) end
  if col.attribute then return row[col.attribute] end
  return nil
end

local function cellNode(col, row)
  local rendered = col.render and col.render(row) or nil
  if rendered == nil then
    local value = cellValue(col, row)
    if value == nil or value == "" then return stock.ui.muted("-") end
    return dom.text(tostring(value))
  end
  if type(rendered) == "string" then return dom.text(rendered) end
  return rendered
end

--- 行操作：一个 ⋯ 按钮，点开后用 filterBox 选动作
function stock.ui.rowActions(actions, row)
  local applicable = {}
  for _, action in ipairs(actions) do
    if not action.when or action.when(row) then
      applicable[#applicable + 1] = action
    end
  end
  if #applicable == 0 then return dom.text("") end
  return dom.button {
    class = "stock-row-more",
    "⋯",
    onclick = function()
      local options = {}
      for _, action in ipairs(applicable) do
        options[#options + 1] = { name = action.label }
      end
      local picked = editor.filterBox("操作", options)
      if not picked then return end
      local label = picked.name
      for _, action in ipairs(applicable) do
        if action.label == label then
          action.run(row)
          return
        end
      end
    end,
  }
end

--- 表格封装：columns 里可用 attribute / value / render / sortable
function stock.ui.table(rows, columns, opts)
  opts = opts or {}
  rows = rows or {}
  local state = tableState(opts.stateKey)

  local visible = {}
  local query = state.query and tostring(state.query):lower() or ""
  for _, row in ipairs(rows) do
    local keep = query == ""
    if not keep then
      for _, col in ipairs(columns) do
        local value = cellValue(col, row)
        if value ~= nil and tostring(value):lower():find(query, 1, true) then
          keep = true
          break
        end
      end
    end
    if keep then visible[#visible + 1] = row end
  end

  local sortColumn = state.sortCol and columns[state.sortCol] or nil
  if sortColumn then
    table.sort(visible, function(a, b)
      local va, vb = cellValue(sortColumn, a), cellValue(sortColumn, b)
      if va == nil and vb == nil then return false end
      if va == nil then return false end
      if vb == nil then return true end
      if type(va) == "number" and type(vb) == "number" then
        if state.dir > 0 then return va < vb end
        return va > vb
      end
      local sa, sb = tostring(va), tostring(vb)
      if state.dir > 0 then return sa < sb end
      return sa > sb
    end)
  end

  local header = dom.tr {}
  for index, col in ipairs(columns) do
    local arrow = ""
    if state.sortCol == index then
      arrow = state.dir > 0 and " ▲" or " ▼"
    end
    local spec = {
      class = col.sortable and "stock-th stock-th-sortable" or "stock-th",
      (col.label or "") .. arrow,
    }
    if col.sortable then
      spec.onclick = function()
        if state.sortCol == index then
          if state.dir > 0 then
            state.dir = -1
          else
            state.sortCol = nil
            state.dir = 1
          end
        else
          state.sortCol = index
          state.dir = 1
        end
        event.dispatch("stock:data", "table")
      end
    end
    header.appendChild(dom.th(spec))
  end
  if opts.actions then
    header.appendChild(dom.th { class = "stock-th" })
  end

  local body = {}
  for _, row in ipairs(visible) do
    local cells = {}
    for _, col in ipairs(columns) do
      cells[#cells + 1] = dom.td { class = "stock-td", cellNode(col, row) }
    end
    if opts.actions then
      cells[#cells + 1] = dom.td {
        class = "stock-td stock-td-actions",
        stock.ui.rowActions(opts.actions, row),
      }
    end
    body[#body + 1] = dom.tr { cells }
  end

  local filterInput = nil
  if #rows >= 12 and opts.filter ~= false then
    filterInput = dom.input {
      class = "stock-table-filter",
      type = "search",
      placeholder = "筛选（回车或失焦生效）",
      value = state.query or "",
      onchange = function(e)
        state.query = e.target.value or ""
        event.dispatch("stock:data", "table")
      end,
    }
  end

  if #visible == 0 then
    return dom.div {
      class = "stock-table-wrap",
      filterInput,
      stock.ui.empty(opts.empty),
    }
  end

  return dom.div {
    class = "stock-table-wrap",
    filterInput,
    dom.table {
      class = "stock-table",
      dom.thead { header },
      dom.tbody { body },
    },
  }
end

--- 刷新按钮 + 最近更新时间
function stock.ui.refreshRow(key, loadFn, opts)
  opts = opts or {}
  local entry = stock.data[key] or {}
  local at = entry.at and os.date("%m-%d %H:%M", entry.at) or "未加载"
  return dom.div {
    class = "stock-refresh-row",
    widgets.button(opts.label or "刷新", function() loadFn() end),
    dom.span { class = "stock-muted", at },
    opts.extra,
  }
end

--- 把 4 个面板入口排成一行
function stock.ui.switcher()
  local items = {
    { "自选", "Stock: 打开自选行情" },
    { "板块", "Stock: 板块行情" },
    { "涨停", "Stock: 涨停池" },
    { "人气", "Stock: 人气榜" },
    { "龙虎榜", "Stock: 龙虎榜" },
    { "快讯", "Stock: 快讯" },
    { "日历", "Stock: 财经日历" },
    { "宏观", "Stock: 宏观速览" },
    { "全球", "Stock: 全球市场" },
  }
  local out = {}
  for _, item in ipairs(items) do
    out[#out + 1] = widgets.commandButton(item[1], item[2])
  end
  return dom.div { class = "stock-switcher", out }
end
```
