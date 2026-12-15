---
name: Library/Stock
tags: meta/library
description: A 股自选行情：自选报价、大盘速览、持仓盈亏、板块、涨停、龙虎榜、快讯、宏观与全球市场，数据来自自部署的 AKTools。
author: linux
requires:
- Stock/Boards.md
- Stock/Market.md
- Stock/News.md
- Stock/Detail.md
- Stock/Macro.md
- Stock/Global.md
---

# A 股自选行情

通过自部署的 [AKTools](https://aktools.akfamily.xyz/) 获取 A 股 / ETF / 指数行情。

- 配置：**Workbench → Configuration → 行情**
- 自选：**Stock: 添加自选** / **Stock: 刷新自选行情** / **Stock: 打开自选行情**
- 任意页面内嵌：`${stock.panel()}`
- 其它面板：**Stock: 板块行情**、**Stock: 涨停池**、**Stock: 人气榜**、**Stock: 龙虎榜**、**Stock: 快讯**、**Stock: 财经日历**、**Stock: 宏观速览**、**Stock: 全球市场**
- 个股详情：自选表格行尾 ⋯ → **详情**（K 线、资金流向、新闻、估值与财务）

行情只在手动刷新时请求，没有定时任务；自选与持仓都存在 `Stock/Watchlist` 页面上，行情快照只存在本机。

这个库由多个页面组成：主页面注册命令，`Stock/` 下的页面各负责一组面板，安装时由 `requires` 一并装好。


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

--- 自选与持仓放在页面 Stock/Watchlist 上，方便手改，也方便外部工具/agent 直接改文件
local DATA_PAGE = "Stock/Watchlist"
local CODES_FENCE = "```stock-codes"
local POSITIONS_FENCE = "```stock-positions"

--- 读页面：不存在时 SB 会抛 "Not found"，这里统一兜成 nil
local function readPageText(name)
  local ok, text = pcall(function() return space.readPage(name) end)
  if ok and type(text) == "string" then return text end
  return nil
end

--- 取出某个代码块的内容（按行首围栏匹配，避免误伤行内反引号）
local function blockBody(text, lang)
  if type(text) ~= "string" then return nil end
  local open = "```" .. lang
  local startAt = text:find(open, 1, true)
  if not startAt then return nil end
  local bodyAt = text:find("\n", startAt + #open, true)
  if not bodyAt then return nil end
  local endAt = text:find("```", bodyAt, true)
  if not endAt then return nil end
  return text:sub(bodyAt + 1, endAt - 1)
end

--- 写入/替换页面里的某个代码块，页面不存在时创建，其它内容保留
local function upsertBlock(lang, block)
  local text = readPageText(DATA_PAGE)
  if type(text) ~= "string" then
    text = "# 自选与持仓\n\n插件只改下面两个代码块，其它内容可以随便写。\n"
  end
  local open = "```" .. lang
  local startAt = text:find(open, 1, true)
  if startAt then
    local endAt = text:find("```", startAt + #open, true)
    if endAt then
      text = text:sub(1, startAt - 1) .. block .. text:sub(endAt + 3)
    else
      if text:sub(-1) ~= "\n" then text = text .. "\n" end
      text = text .. block .. "\n"
    end
  else
    if text ~= "" and text:sub(-1) ~= "\n" then text = text .. "\n" end
    text = text .. "\n" .. block .. "\n"
  end
  space.writePage(DATA_PAGE, text)
end

local function codeLines(body)
  local list = {}
  for line in (body or ""):gmatch("[^\n]+") do
    local code = line:gsub("^%s+", ""):gsub("%s+$", "")
    if code ~= "" and code:sub(1, 1) ~= "#" and code:sub(1, 2) ~= "--" then
      list[#list + 1] = code
    end
  end
  return list
end

local function parseCodes(text)
  return codeLines(blockBody(text, "stock-codes"))
end

local function renderCodes(list)
  local lines = { CODES_FENCE }
  for _, code in ipairs(list) do
    lines[#lines + 1] = tostring(code)
  end
  lines[#lines + 1] = "```"
  return table.concat(lines, "\n")
end

local function numText(value)
  if value % 1 == 0 then return string.format("%.0f", value) end
  local text = string.format("%.4f", value)
  return (text:gsub("0+$", ""):gsub("%.$", ""))
end

local function parsePositions(text)
  local map = {}
  for _, line in ipairs(codeLines(blockBody(text, "stock-positions"))) do
    local code, shares, cost = line:match("^(%S+)%s+(%S+)%s+(%S+)")
    local s = tonumber(shares or "")
    local c = tonumber(cost or "")
    if code and s and c and s > 0 and c > 0 then
      map[code] = { shares = s, cost = c }
    end
  end
  return map
end

local function renderPositions(map)
  local codes = {}
  for code in pairs(map) do
    codes[#codes + 1] = code
  end
  table.sort(codes)
  local lines = { POSITIONS_FENCE }
  for _, code in ipairs(codes) do
    local pos = map[code]
    lines[#lines + 1] = code .. " " .. numText(pos.shares) .. " " .. numText(pos.cost)
  end
  lines[#lines + 1] = "```"
  return table.concat(lines, "\n")
end

local function countKeys(map)
  local n = 0
  for _ in pairs(map) do n = n + 1 end
  return n
end

function stock.symbols()
  local text = readPageText(DATA_PAGE)
  local list = parseCodes(text)
  if #list > 0 then return list end
  -- 页面里还没有 stock-codes 块时，先沿用本机 clientStore 里的旧数据
  if blockBody(text, "stock-codes") == nil then
    local legacy = clientStore.get("stock.symbols")
    if type(legacy) == "table" then return legacy end
  end
  return list
end

function stock.setSymbols(list)
  pcall(function() upsertBlock("stock-codes", renderCodes(list)) end)
  event.dispatch("stock:refreshed", {})
end

--- 把 clientStore 里的旧自选与持仓合并进 Stock/Watchlist，成功后删除旧 key
function stock.migrateLegacyData()
  local legacyCodes = clientStore.get("stock.symbols")
  local legacyPos = clientStore.get("stock.positions")
  local hasCodes = type(legacyCodes) == "table" and #legacyCodes > 0
  local hasPos = type(legacyPos) == "table" and countKeys(legacyPos) > 0

  if not hasCodes and not hasPos then
    editor.flashNotification("没有需要迁移的旧数据（clientStore 里是空的）")
    return
  end

  local addedCodes = 0
  if hasCodes then
    local current = parseCodes(readPageText(DATA_PAGE))
    local seen = {}
    for _, code in ipairs(current) do
      seen[tostring(code):lower()] = true
    end
    for _, code in ipairs(legacyCodes) do
      local key = tostring(code):lower()
      if key ~= "" and not seen[key] then
        seen[key] = true
        current[#current + 1] = tostring(code)
        addedCodes = addedCodes + 1
      end
    end
    local ok, err = pcall(function() upsertBlock("stock-codes", renderCodes(current)) end)
    if not ok then
      editor.flashNotification("写入自选失败：" .. tostring(err), "error")
      return
    end
    pcall(function() clientStore.delete("stock.symbols") end)
  end

  local addedPos = 0
  if hasPos then
    local current = parsePositions(readPageText(DATA_PAGE))
    for code, pos in pairs(legacyPos) do
      local s = tonumber(pos.shares)
      local c = tonumber(pos.cost)
      if current[code] == nil and s and c and s > 0 and c > 0 then
        current[code] = { shares = s, cost = c }
        addedPos = addedPos + 1
      end
    end
    local ok, err = pcall(function() upsertBlock("stock-positions", renderPositions(current)) end)
    if not ok then
      editor.flashNotification("写入持仓失败：" .. tostring(err), "error")
      return
    end
    pcall(function() clientStore.delete("stock.positions") end)
  end

  event.dispatch("stock:refreshed", {})
  editor.flashNotification(string.format(
    "已迁移：自选新增 %d 只，持仓新增 %d 条",
    addedCodes, addedPos
  ))
end

--- 添加自选；已存在返回 false
function stock.addSymbol(code)
  code = tostring(code or "")
  if code == "" then return false end
  local list = stock.symbols()
  for _, c in ipairs(list) do
    if tostring(c):lower() == code:lower() then return false end
  end
  table.insert(list, code)
  stock.setSymbols(list)
  return true
end

--- code → { shares = number, cost = number }
function stock.positions()
  local text = readPageText(DATA_PAGE)
  local map = parsePositions(text)
  if countKeys(map) > 0 then return map end
  -- 页面里还没有 stock-positions 块时，先沿用本机 clientStore 里的旧数据
  if blockBody(text, "stock-positions") == nil then
    local legacy = clientStore.get("stock.positions")
    if type(legacy) == "table" then return legacy end
  end
  return map
end

function stock.setPosition(code, shares, cost)
  local map = stock.positions()
  map[code] = { shares = shares, cost = cost }
  pcall(function() upsertBlock("stock-positions", renderPositions(map)) end)
  event.dispatch("stock:refreshed", {})
end

function stock.removePosition(code)
  local map = stock.positions()
  map[code] = nil
  pcall(function() upsertBlock("stock-positions", renderPositions(map)) end)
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

-- ---------------------------------------------------------------- 通用工具

--- 跨页面共用：数值 / 文本 / 市场判断 / 日期
stock.num = num

function stock.text(v)
  if type(v) == "string" then return v end
  if type(v) == "number" then return tostring(v) end
  return ""
end

--- 6 位代码推测交易所前缀
function stock.marketOf(code)
  local c = stock.normalizeCode(code)
  local first = c:sub(1, 1)
  if first == "6" or first == "9" or first == "5" then return "sh" end
  if first == "4" or first == "8" then return "bj" end
  return "sz"
end

function stock.dateOffset(days)
  return os.date("%Y%m%d", os.time() + days * 86400)
end

function stock.isoOffset(days)
  return os.date("%Y-%m-%d", os.time() + days * 86400)
end

function stock.formatHms(raw)
  local digits = tostring(raw or ""):match("^(%d%d%d%d%d%d)$")
  if not digits then return tostring(raw or "") end
  return digits:sub(1, 2) .. ":" .. digits:sub(3, 4)
end

function stock.trimNum(v)
  if type(v) ~= "number" then return "-" end
  local s = string.format("%.4f", v)
  s = s:gsub("0+$", ""):gsub("%.$", "")
  return s
end

function stock.sample(values, count)
  if #values <= count then return values end
  local out = {}
  local step = (#values - 1) / (count - 1)
  for i = 1, count do
    out[#out + 1] = values[math.floor((i - 1) * step) + 1]
  end
  return out
end

--- 面板数据缓存：key → { value, at, error }
stock.data = stock.data or {}

--- 执行 loader 并缓存结果，完成后广播 stock:data 触发视图重绘
function stock.load(key, loader)
  local ok, value, err = pcall(loader)
  local entry = stock.data[key] or {}
  if ok and value ~= nil then
    entry.value, entry.at, entry.error = value, os.time(), nil
  else
    entry.error = (not ok) and tostring(value) or (err or "未知错误")
  end
  stock.data[key] = entry
  event.dispatch("stock:data", key)
  return entry.value
end

function stock.cached(key)
  local entry = stock.data[key]
  return entry and entry.value or nil
end

--- 行情快照里按代码找一只
function stock.quoteByCode(code)
  local key = stock.lookupKey(code)
  for _, q in ipairs(stock.state().quotes) do
    if q.code == key then return q end
  end
  return nil
end

-- ------------------------------------------------------------------ 板块

--- 行业 / 概念板块行情。kind = "industry" | "concept"
function stock.fetchBoards(kind)
  local nameApi = kind == "concept" and "stock_board_concept_name_ths"
    or "stock_board_industry_name_ths"
  local flowApi = kind == "concept" and "stock_fund_flow_concept_ths"
    or "stock_fund_flow_industry_ths"

  local names, err = stock.api(nameApi)
  if not names then return nil, err end
  local codeByName = {}
  for _, r in ipairs(names) do
    if r["name"] then codeByName[r["name"]] = r["code"] end
  end

  local flows, ferr = stock.api(flowApi)
  if not flows then return nil, ferr end

  local updown = {}
  if kind == "industry" then
    local summary = stock.api("stock_board_industry_summary_ths")
    if summary then
      for _, r in ipairs(summary) do
        local board = r["板块"]
        if board then
          updown[board] = { up = num(r["上涨家数"]) or 0, down = num(r["下跌家数"]) or 0 }
        end
      end
    end
  end

  local out = {}
  for _, r in ipairs(flows) do
    local name = r["行业"]
    if name and name ~= "" then
      local ud = updown[name]
      out[#out + 1] = {
        code = codeByName[name] or name,
        name = name,
        price = num(r["行业指数"]) or 0,
        changePct = num(r["行业-涨跌幅"]) or 0,
        upCount = ud and ud.up or 0,
        downCount = ud and ud.down or 0,
        leadStock = r["领涨股"] or "",
        leadStockPct = num(r["领涨股-涨跌幅"]) or 0,
      }
    end
  end
  return out
end

--- 板块成分股（东财源，按板块名称查询）
function stock.fetchBoardCons(kind, name)
  local api = kind == "concept" and "stock_board_concept_cons_em"
    or "stock_board_industry_cons_em"
  local rows, err = stock.api(api, { symbol = name })
  if not rows then return nil, err end
  local out = {}
  for _, r in ipairs(rows) do
    if r["代码"] and r["名称"] then
      out[#out + 1] = {
        code = stock.normalizeCode(r["代码"]),
        name = r["名称"],
        price = num(r["最新价"]) or 0,
        changePct = num(r["涨跌幅"]) or 0,
        turnover = num(r["换手率"]) or 0,
      }
    end
  end
  table.sort(out, function(a, b) return a.changePct > b.changePct end)
  return out
end

-- ------------------------------------------------------------------ 人气榜

function stock.fetchHotRank()
  local rows, err = stock.api("stock_hot_rank_em")
  if not rows then return nil, err end
  local out = {}
  for _, r in ipairs(rows) do
    if r["代码"] and r["股票名称"] then
      out[#out + 1] = {
        rank = num(r["当前排名"]) or 0,
        code = stock.normalizeCode(r["代码"]),
        name = r["股票名称"],
        price = num(r["最新价"]) or 0,
        change = num(r["涨跌额"]) or 0,
        changePct = num(r["涨跌幅"]) or 0,
      }
    end
  end
  return out
end

-- ------------------------------------------------------------------ 涨停池

--- 涨停池；非交易日自动回退，最多回退 maxBack 天
function stock.fetchLimitUp(maxBack)
  maxBack = maxBack or 6
  for i = 0, maxBack do
    local date = stock.dateOffset(-i)
    local rows = stock.api("stock_zt_pool_em", { date = date })
    if rows and #rows > 0 then
      local out = {}
      for _, r in ipairs(rows) do
        if r["代码"] and r["名称"] then
          out[#out + 1] = {
            code = stock.normalizeCode(r["代码"]),
            name = r["名称"],
            price = num(r["最新价"]) or 0,
            changePct = num(r["涨跌幅"]) or 0,
            amount = num(r["成交额"]) or 0,
            turnover = num(r["换手率"]) or 0,
            sealAmount = num(r["封板资金"]) or 0,
            firstSealTime = stock.formatHms(r["首次封板时间"]),
            breakCount = num(r["炸板次数"]) or 0,
            limitCount = num(r["连板数"]) or 1,
            industry = r["所属行业"] or "",
          }
        end
      end
      table.sort(out, function(a, b)
        if a.limitCount ~= b.limitCount then return a.limitCount > b.limitCount end
        return a.sealAmount > b.sealAmount
      end)
      return { date = date, rows = out }
    end
  end
  return nil, "最近几个交易日都没有取到涨停池数据"
end

-- ------------------------------------------------------------------ 龙虎榜

function stock.fetchDragonTiger(days)
  days = days or 10
  local rows, err = stock.api("stock_lhb_detail_em", {
    start_date = stock.dateOffset(-days),
    end_date = stock.dateOffset(0),
  })
  if not rows then return nil, err end
  local out = {}
  for _, r in ipairs(rows) do
    local code = stock.normalizeCode(r["代码"])
    if code:match("^%d%d%d%d%d%d$") then
      out[#out + 1] = {
        code = code,
        name = r["名称"] or code,
        date = stock.text(r["上榜日"]),
        close = num(r["收盘价"]) or 0,
        changePct = num(r["涨跌幅"]) or 0,
        netBuy = num(r["龙虎榜净买额"]) or 0,
        netBuyRatio = num(r["净买额占总成交比"]) or 0,
        turnover = num(r["换手率"]) or 0,
        reason = r["解读"] or "",
        listReason = r["上榜原因"] or "",
      }
    end
  end
  table.sort(out, function(a, b)
    if a.date ~= b.date then return a.date > b.date end
    return a.netBuy > b.netBuy
  end)
  return out
end

-- ------------------------------------------------------------------ 快讯

function stock.fetchTelegraph()
  local rows, err = stock.api("stock_news_global_cls")
  if not rows then return nil, err end
  local out = {}
  for _, r in ipairs(rows) do
    local content = stock.text(r["内容"])
    if content ~= "" then
      out[#out + 1] = {
        title = stock.text(r["标题"]),
        content = content,
        date = stock.text(r["发布日期"]):sub(1, 10),
        time = stock.text(r["发布时间"]),
      }
    end
  end
  return out
end

--- 新闻联播文字稿，date 为 YYYYMMDD
function stock.fetchCctv(date)
  local rows, err = stock.api("alternative_news_cctv", { date = date })
  if not rows then return nil, err end
  local out = {}
  for _, r in ipairs(rows) do
    if r["title"] and r["title"] ~= "" then
      out[#out + 1] = {
        date = stock.text(r["date"]),
        title = r["title"],
        content = r["content"] or "",
      }
    end
  end
  return out
end

--- 财经日历：过去 back 天到未来 ahead 天，逐日查询并去重
function stock.fetchCalendar(back, ahead)
  back, ahead = back or 2, ahead or 7
  local events, seen, failures = {}, {}, 0
  for i = -back, ahead do
    local date = stock.dateOffset(i)
    local rows = stock.api("macro_calendar_baidu", { date = date })
    if not rows then
      failures = failures + 1
    else
      for _, r in ipairs(rows) do
        local event = stock.text(r["事件"])
        if event ~= "" then
          local key = tostring(r["日期"]) .. "|" .. tostring(r["时间"]) .. "|" .. event
          if not seen[key] then
            seen[key] = true
            events[#events + 1] = {
              date = stock.text(r["日期"]),
              time = stock.text(r["时间"]),
              region = stock.text(r["地区"]),
              event = event,
              actual = num(r["公布"]),
              forecast = num(r["预期"]),
              previous = num(r["前值"]),
              importance = num(r["重要性"]) or 1,
            }
          end
        end
      end
    end
  end
  if #events == 0 and failures > 0 then
    return nil, failures .. " 个日期请求失败"
  end
  table.sort(events, function(a, b)
    if a.date ~= b.date then return a.date < b.date end
    return a.time < b.time
  end)
  return events
end

-- ------------------------------------------------------------------ 个股详情

--- 近 days 个自然日的日 K 线
function stock.fetchCandles(code, days)
  days = days or 120
  local startD, endD = stock.dateOffset(-days), stock.dateOffset(0)
  local rows, err
  if stock.isIndexCode(code) then
    rows, err = stock.api("index_zh_daily_em", {
      symbol = code:lower(), start_date = startD, end_date = endD,
    })
    if not rows then return nil, err end
    local out = {}
    for _, r in ipairs(rows) do
      out[#out + 1] = {
        date = stock.text(r.date):sub(1, 10),
        open = num(r.open) or 0, close = num(r.close) or 0,
        high = num(r.high) or 0, low = num(r.low) or 0,
        volume = num(r.volume) or 0,
      }
    end
    return out
  end

  local api = stock.isEtfCode(code) and "fund_etf_hist_em" or "stock_zh_a_hist_em"
  rows, err = stock.api(api, {
    symbol = stock.normalizeCode(code),
    period = "daily",
    start_date = startD,
    end_date = endD,
    adjust = "qfq",
  })
  if not rows then return nil, err end
  local out = {}
  for _, r in ipairs(rows) do
    out[#out + 1] = {
      date = stock.text(r["日期"]):sub(1, 10),
      open = num(r["开盘"]) or 0, close = num(r["收盘"]) or 0,
      high = num(r["最高"]) or 0, low = num(r["最低"]) or 0,
      volume = num(r["成交量"]) or 0,
    }
  end
  return out
end

--- 个股资金流向（近 100 日，按日期升序）
function stock.fetchFundFlow(code)
  local rows, err = stock.api("stock_fund_flow_individual_hist_em", {
    symbol = stock.normalizeCode(code),
    market = stock.marketOf(code),
  })
  if not rows then return nil, err end
  local out = {}
  for _, r in ipairs(rows) do
    out[#out + 1] = {
      date = stock.text(r["日期"]):sub(1, 10),
      changePct = num(r["涨跌幅"]) or 0,
      mainNet = num(r["主力净流入-净额"]) or 0,
      superLargeNet = num(r["超大单净流入-净额"]) or 0,
      largeNet = num(r["大单净流入-净额"]) or 0,
    }
  end
  table.sort(out, function(a, b) return a.date < b.date end)
  return out
end

function stock.fetchStockNews(code)
  local rows, err = stock.api("stock_news_em", { symbol = stock.normalizeCode(code) })
  if not rows then return nil, err end
  local out = {}
  for _, r in ipairs(rows) do
    local title = stock.text(r["新闻标题"])
    if title ~= "" then
      out[#out + 1] = {
        title = title,
        summary = stock.text(r["新闻内容"]),
        source = stock.text(r["文章来源"]),
        publishedAt = stock.text(r["发布时间"]),
        url = stock.text(r["新闻链接"]),
      }
    end
  end
  return out
end

--- 估值走势，indicator 例如「市盈率(TTM)」「市净率」
function stock.fetchValuation(code, indicator)
  local rows, err = stock.api("stock_zh_valuation_baidu", {
    symbol = stock.normalizeCode(code),
    indicator = indicator,
    period = "近一年",
  })
  if not rows then return nil, err end
  local out = {}
  for _, r in ipairs(rows) do
    local date = stock.text(r.date)
    local value = num(r.value)
    if #date == 10 and value ~= nil then
      out[#out + 1] = { date = date, value = value }
    end
  end
  table.sort(out, function(a, b) return a.date < b.date end)
  return out
end

--- 财务摘要：按报告期展开，只保留有数值的指标
function stock.fetchFinancial(code)
  local rows, err = stock.api("stock_financial_abstract", {
    symbol = stock.normalizeCode(code),
  })
  if not rows then return nil, err end

  local periods, seenPeriod = {}, {}
  for _, r in ipairs(rows) do
    for key in pairs(r) do
      if type(key) == "string" and key:match("^%d%d%d%d%d%d%d%d$") and not seenPeriod[key] then
        seenPeriod[key] = true
        periods[#periods + 1] = key
      end
    end
  end
  table.sort(periods)

  local out = {}
  for _, r in ipairs(rows) do
    local values = {}
    for _, period in ipairs(periods) do
      local value = num(r[period])
      if value ~= nil then
        values[#values + 1] = {
          period = period:sub(1, 4) .. "-" .. period:sub(5, 6) .. "-" .. period:sub(7, 8),
          value = value,
        }
      end
    end
    if #values > 0 then
      out[#out + 1] = {
        group = stock.text(r["选项"]),
        name = stock.text(r["指标"]),
        values = values,
      }
    end
  end
  return out
end

-- ------------------------------------------------------------------ 宏观

local function parseStatsb(rows, field)
  local out = {}
  for _, r in ipairs(rows or {}) do
    local y, m = stock.text(r["月份"]):match("(%d%d%d%d)年(%d%d)月")
    local value = num(r[field])
    if y and value ~= nil then
      out[#out + 1] = { date = y .. "-" .. m, value = value }
    end
  end
  table.sort(out, function(a, b) return a.date < b.date end)
  return out
end

local function parseQuarters(rows)
  local out = {}
  for _, r in ipairs(rows or {}) do
    local text = stock.text(r["季度"])
    local y, q = text:match("(%d%d%d%d)年第1%-(%d)季度")
    if not y then y, q = text:match("(%d%d%d%d)年第(%d)季度") end
    local value = num(r["国内生产总值-同比增长"])
    if y and value ~= nil then
      out[#out + 1] = { date = y .. "-Q" .. q, value = value }
    end
  end
  table.sort(out, function(a, b) return a.date < b.date end)
  return out
end

local function parseCompactMonth(rows, field)
  local out = {}
  for _, r in ipairs(rows or {}) do
    local y, m = stock.text(r["月份"]):match("^(%d%d%d%d)(%d%d)$")
    local value = num(r[field])
    if y and value ~= nil then
      out[#out + 1] = { date = y .. "-" .. m, value = value }
    end
  end
  table.sort(out, function(a, b) return a.date < b.date end)
  return out
end

local function calcDelta(points)
  local latest, prev = points[#points], points[#points - 1]
  if latest and prev then return latest.value - prev.value end
  return nil
end

local function sparkCard(key, label, source, unit, points, metaRight)
  local latest = points[#points]
  return {
    key = key,
    label = label,
    source = source,
    value = latest and (stock.trimNum(latest.value) .. unit) or "-",
    delta = calcDelta(points),
    deltaUnit = unit,
    metaLeft = latest and latest.date or "",
    metaRight = metaRight,
    spark = { points = points, unit = unit },
  }
end

--- 宏观卡片清单；每张卡片独立请求，失败互不影响
function stock.fetchMacroCards()
  local cards, errors = {}, {}

  local function add(fn)
    local ok, card = pcall(fn)
    if ok and card then
      cards[#cards + 1] = card
    elseif not ok then
      errors[#errors + 1] = tostring(card)
    end
  end

  add(function()
    local rows = stock.api("stock_fund_flow_market_em")
    if not rows then return nil end
    local days = {}
    for _, r in ipairs(rows) do
      days[#days + 1] = {
        date = stock.text(r["日期"]):sub(1, 10),
        mainNet = num(r["主力净流入-净额"]) or 0,
        shClose = num(r["上证-收盘价"]) or 0,
        shPct = num(r["上证-涨跌幅"]) or 0,
      }
    end
    table.sort(days, function(a, b) return a.date < b.date end)
    local last = days[#days]
    if not last then return nil end
    local values = {}
    for i = math.max(1, #days - 59), #days do
      values[#values + 1] = days[i].mainNet
    end
    return {
      key = "market-flow",
      label = "大盘主力净流入",
      source = "东方财富（近 60 日）",
      value = (last.mainNet >= 0 and "+" or "-") .. stock.fmtAmount(math.abs(last.mainNet)),
      metaLeft = string.format("上证 %.2f（%+.2f%%）", last.shClose, last.shPct),
      metaRight = last.date,
      bars = values,
      wide = true,
    }
  end)

  add(function()
    local rows = stock.api("bond_china_yield", {
      start_date = stock.dateOffset(-180), end_date = stock.dateOffset(0),
    })
    if not rows then return nil end
    local points, y1 = {}, nil
    for _, r in ipairs(rows) do
      local v10 = num(r["10年"])
      if v10 ~= nil then
        points[#points + 1] = { date = stock.text(r["日期"]):sub(1, 10), value = v10 }
      end
      if num(r["1年"]) ~= nil then y1 = num(r["1年"]) end
    end
    table.sort(points, function(a, b) return a.date < b.date end)
    if #points == 0 then return nil end
    local card = sparkCard("bond", "国债收益率 10年", "中债（近半年）", "%", points,
      y1 and ("1年期 " .. stock.trimNum(y1) .. "%") or nil)
    return card
  end)

  add(function()
    local rows = stock.api("stock_margin_sse", {
      start_date = stock.dateOffset(-90), end_date = stock.dateOffset(0),
    })
    if not rows then return nil end
    local series = {}
    for _, r in ipairs(rows) do
      local raw = stock.text(r["信用交易日期"])
      local balance = num(r["融资融券余额"])
      if #raw == 8 and balance and balance > 0 then
        series[#series + 1] = {
          date = raw:sub(1, 4) .. "-" .. raw:sub(5, 6) .. "-" .. raw:sub(7, 8),
          value = balance / 1e8,
        }
      end
    end
    table.sort(series, function(a, b) return a.date < b.date end)
    local latest = series[#series]
    if not latest then return nil end
    local szse = stock.api("stock_margin_szse", { date = stock.dateOffset(0) })
    local metaRight = nil
    if szse and szse[1] then
      local v = num(szse[1]["融资融券余额"])
      if v and v > 0 then metaRight = string.format("深市 %d亿", math.floor(v + 0.5)) end
    end
    return {
      key = "margin",
      label = "两融余额（沪市）",
      source = "上交所（近 90 天）",
      value = string.format("%d亿元", math.floor(latest.value + 0.5)),
      delta = calcDelta(series),
      deltaUnit = "亿元",
      metaLeft = latest.date,
      metaRight = metaRight,
      spark = { points = series },
    }
  end)

  add(function()
    local rows = stock.api("interest_rate_lpr_em")
    if not rows then return nil end
    local points, latest5y = {}, nil
    for _, r in ipairs(rows) do
      local date = stock.text(r["日期"]):sub(1, 7)
      local v = num(r["1年期LPR"])
      if #date == 7 and v ~= nil then
        points[#points + 1] = { date = date, value = v }
      end
      local v5 = num(r["5年期以上LPR"])
      if v5 ~= nil and (not latest5y or date > latest5y.date) then
        latest5y = { date = date, value = v5 }
      end
    end
    table.sort(points, function(a, b) return a.date < b.date end)
    if #points == 0 then return nil end
    return sparkCard("lpr", "LPR 1年期", "全国银行间同业拆借中心", "%", points,
      latest5y and ("5年期 " .. stock.trimNum(latest5y.value) .. "%") or nil)
  end)

  local statsbSpecs = {
    { "cpi", "CPI 同比", "macro_china_cpi", "全国-同比增长", "国家统计局", "%" },
    { "ppi", "PPI 同比", "macro_china_ppi", "当月同比增长", "国家统计局", "%" },
    { "pmi", "制造业 PMI", "macro_china_pmi", "制造业-指数", "国家统计局", "" },
    { "retail", "社零 同比", "macro_china_consumer_goods_retail", "同比增长", "国家统计局", "%" },
    { "industry", "工业增加值 同比", "macro_china_industrial_value_added", "同比增长", "国家统计局", "%" },
    { "m2", "M2 货币供应 同比", "macro_china_money_supply_em", "货币和准货币(M2)-同比增长", "国家统计局", "%" },
  }
  for _, spec in ipairs(statsbSpecs) do
    local key, label, api, field, source, unit = spec[1], spec[2], spec[3], spec[4], spec[5], spec[6]
    add(function()
      local rows = stock.api(api)
      if not rows then return nil end
      local points = parseStatsb(rows, field)
      if #points == 0 then return nil end
      return sparkCard(key, label, source, unit, points)
    end)
  end

  add(function()
    local rows = stock.api("macro_china_customs_trade")
    if not rows then return nil end
    local exports = parseStatsb(rows, "当月出口额-同比增长")
    if #exports == 0 then return nil end
    local imports = parseStatsb(rows, "当月进口额-同比增长")
    local latest = exports[#exports]
    local sameMonth = nil
    for _, p in ipairs(imports) do
      if p.date == latest.date then sameMonth = p end
    end
    return sparkCard("trade", "出口 同比", "海关总署（月度）", "%", exports,
      sameMonth and ("进口 " .. stock.trimNum(sameMonth.value) .. "%") or nil)
  end)

  add(function()
    local rows = stock.api("macro_china_gdp")
    if not rows then return nil end
    local points = parseQuarters(rows)
    if #points == 0 then return nil end
    return sparkCard("gdp", "GDP 同比", "国家统计局（季度）", "%", points)
  end)

  add(function()
    local rows = stock.api("macro_china_social_financing")
    if not rows then return nil end
    local points = parseCompactMonth(rows, "社会融资规模增量")
    if #points == 0 then return nil end
    return sparkCard("social-financing", "社融增量", "金十（更新较慢）", "亿元", points)
  end)

  return { cards = cards, errors = errors }
end

-- ------------------------------------------------------------------ 全球市场

local GLOBAL_INDEX_SPECS = {
  { name = "道琼斯", code = "DJIA", source = "us", symbol = ".DJI" },
  { name = "标普500", code = "SPX", source = "us", symbol = ".INX" },
  { name = "纳斯达克", code = "IXIC", source = "us", symbol = ".IXIC" },
  { name = "英国富时100", code = "UKX", source = "global", symbol = "英国富时100指数" },
  { name = "德国DAX", code = "DAX", source = "global", symbol = "德国DAX 30种股价指数" },
  { name = "法国CAC40", code = "CAC", source = "global", symbol = "法CAC40指数" },
  { name = "欧洲Stoxx50", code = "SX5E", source = "global", symbol = "欧洲Stoxx50指数" },
  { name = "日经225", code = "NKY", source = "global", symbol = "日经225指数" },
  { name = "韩国KOSPI", code = "KOSPI", source = "global", symbol = "首尔综合指数" },
  { name = "台湾加权", code = "TWJQ", source = "global", symbol = "中国台湾加权指数" },
  { name = "印度SENSEX", code = "SENSEX", source = "global", symbol = "印度孟买SENSEX指数" },
  { name = "澳洲AS51", code = "AS51", source = "global", symbol = "澳大利亚标准普尔200指数" },
}

--- 全球指数收盘价（新浪日线，逐个请求）
function stock.fetchGlobalIndices()
  local out, failures = {}, 0
  for _, spec in ipairs(GLOBAL_INDEX_SPECS) do
    local api = spec.source == "us" and "index_us_daily_sina" or "index_global_hist_sina"
    local rows = stock.api(api, { symbol = spec.symbol })
    if rows then
      local valid = {}
      for i = #rows, 1, -1 do
        local close = num(rows[i]["close"])
        if close and close > 0 then
          valid[#valid + 1] = { close = close, row = rows[i] }
        end
        if #valid == 2 then break end
      end
      if #valid >= 1 then
        local price = valid[1].close
        local prevClose = valid[2] and valid[2].close or nil
        out[#out + 1] = {
          code = spec.code,
          name = spec.name,
          price = price,
          prevClose = prevClose,
          change = prevClose and (price - prevClose) or 0,
          changePct = prevClose and ((price - prevClose) / prevClose * 100) or 0,
          date = stock.text(valid[1].row["date"]):sub(1, 10),
        }
      else
        failures = failures + 1
      end
    else
      failures = failures + 1
    end
  end
  if #out == 0 then return nil, "全球指数日线接口全部失败" end
  return { quotes = out, failures = failures }
end

--- 港股指数（新浪，38 条里取主要 5 个）
function stock.fetchHkIndices()
  local rows, err = stock.api("index_hk_spot_sina")
  if not rows then return nil, err end
  local byCode, all = {}, {}
  for _, r in ipairs(rows) do
    local name = stock.text(r["名称"])
    local price = num(r["最新价"]) or 0
    if name ~= "" and price > 0 then
      local item = {
        code = stock.text(r["代码"]),
        name = name,
        price = price,
        change = num(r["涨跌额"]) or 0,
        changePct = num(r["涨跌幅"]) or 0,
        prevClose = num(r["昨收"]),
      }
      byCode[item.code] = item
      all[#all + 1] = item
    end
  end
  local out = {}
  for _, code in ipairs({ "HSI", "HSCEI", "HSTECH", "HSCCI", "CES300" }) do
    if byCode[code] then out[#out + 1] = byCode[code] end
  end
  if #out == 0 then
    for i = 1, math.min(#all, 8) do out[#out + 1] = all[i] end
  end
  return out
end

local DOMESTIC_FUTURES = {
  "沪深300指数期货", "中证500指数期货", "黄金", "白银", "原油", "螺纹钢", "铁矿石",
  "沪铜", "沪铝", "豆粕", "棕榈", "白糖", "玻璃", "碳酸锂",
}

local FOREIGN_FUTURES = { "GC", "SI", "CL", "HG", "NG", "XAU", "XAG", "BTC" }

--- 期货：国内主力连续（逐品种）+ 外盘（单请求）
function stock.fetchFutures()
  local out = {}
  for _, variety in ipairs(DOMESTIC_FUTURES) do
    local rows = stock.api("futures_zh_realtime_sina", { symbol = variety })
    if rows and #rows > 0 then
      local pick = nil
      for _, r in ipairs(rows) do
        if stock.text(r["symbol"]):match("^%u+0$") then
          pick = r
          break
        end
      end
      if not pick then
        local bestVolume = -1
        for _, r in ipairs(rows) do
          local volume = num(r["volume"]) or 0
          if volume > bestVolume then
            bestVolume = volume
            pick = r
          end
        end
      end
      if pick then
        local prevSettle = num(pick["presettlement"])
        local raw = num(pick["trade"])
        local price = (raw and raw > 0) and raw or (prevSettle or 0)
        out[#out + 1] = {
          code = stock.text(pick["symbol"]),
          name = variety,
          price = price,
          prevClose = prevSettle,
          change = prevSettle and (price - prevSettle) or 0,
          changePct = (prevSettle and prevSettle > 0) and ((price - prevSettle) / prevSettle * 100) or 0,
          exchange = stock.text(pick["exchange"]),
          time = stock.text(pick["ticktime"]),
          foreign = false,
        }
      end
    end
  end

  local rows = stock.api("futures_foreign_realtime_sina", {
    symbol = table.concat(FOREIGN_FUTURES, ","),
  })
  if rows then
    for i, r in ipairs(rows) do
      local name = stock.text(r["名称"])
      local price = num(r["最新价"]) or 0
      if name ~= "" and price > 0 then
        out[#out + 1] = {
          code = (#rows == #FOREIGN_FUTURES) and FOREIGN_FUTURES[i] or "",
          name = name,
          price = price,
          prevClose = num(r["昨日结算价"]),
          change = num(r["涨跌额"]) or 0,
          changePct = num(r["涨跌幅"]) or 0,
          exchange = "外盘",
          time = stock.text(r["行情时间"]),
          foreign = true,
        }
      end
    end
  end

  if #out == 0 then return nil, "期货接口全部失败" end
  return out
end

local SGE_SYMBOLS = { "Au99.99", "Au(T+D)", "Ag(T+D)" }

local SGE_NAMES = {
  ["Au99.99"] = "黄金 Au99.99",
  ["Au(T+D)"] = "黄金 T+D",
  ["Ag(T+D)"] = "白银 T+D",
}

--- 上金所现货：分时序列 + 日线昨收
function stock.fetchMetals()
  local out = {}
  for _, symbol in ipairs(SGE_SYMBOLS) do
    local realtime = stock.api("spot_realtime_sge", { symbol = symbol })
    if realtime and #realtime > 0 then
      local latest = realtime[#realtime]
      local price = num(latest["现价"])
      if price then
        local series = {}
        for _, r in ipairs(realtime) do
          local v = num(r["现价"])
          if v then series[#series + 1] = v end
        end
        local prevClose = nil
        local hist = stock.api("spot_hist_sge", { symbol = symbol })
        if hist then
          local bars = {}
          for _, r in ipairs(hist) do
            local close = num(r["close"])
            if close and close > 0 then
              bars[#bars + 1] = { date = stock.text(r["date"]):sub(1, 10), close = close }
            end
          end
          table.sort(bars, function(a, b) return a.date < b.date end)
          local lastBar = bars[#bars]
          if lastBar then
            if lastBar.date == stock.isoOffset(0) and #bars >= 2 then
              prevClose = bars[#bars - 1].close
            else
              prevClose = lastBar.close
            end
          end
        end
        out[#out + 1] = {
          symbol = symbol,
          name = SGE_NAMES[symbol] or symbol,
          price = price,
          prevClose = prevClose,
          changePct = prevClose and ((price - prevClose) / prevClose * 100) or nil,
          intraday = stock.sample(series, 48),
          time = stock.text(latest["更新时间"]),
        }
      end
    end
  end
  if #out == 0 then return nil, "上金所接口全部失败" end
  return out
end

```

## 共享 UI

卡片、迷你图、K 线、表格渲染都放在主页面里，面板只依赖 `stock.ui`。

```space-lua
-- priority: 14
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
-- 注意：Space Lua 里 query 是关键字，变量名不要叫 query（会导致整块解析失败），
-- 自己用 dom 渲染，支持点表头排序、筛选和行操作。

stock.tableState = stock.tableState or {}

local function tableState(key)
  local name = key or "default"
  local state = stock.tableState[name]
  if not state then
    state = { dir = 1, phrase = "" }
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
  local phrase = state.phrase and tostring(state.phrase):lower() or ""
  for _, row in ipairs(rows) do
    local keep = phrase == ""
    if not keep then
      for _, col in ipairs(columns) do
        local value = cellValue(col, row)
        if value ~= nil and tostring(value):lower():find(phrase, 1, true) then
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
      value = state.phrase or "",
      onchange = function(e)
        state.phrase = e.target.value or ""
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

--- 供其它面板复用：按「红涨绿跌」设置给出颜色类名
stock.trendClass = trendClass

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
  local columns = {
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
  }
  return stock.ui.table(list, columns, {
    stateKey = "stock-watchlist",
    empty = "还没有自选。运行 **Stock: 添加自选** 添加证券。",
    actions = {
      { label = "详情", run = function(o)
        if stock.openDetail then
          stock.openDetail(o.code, o.name)
        else
          editor.flashNotification("详情面板未加载", "warning")
        end
      end },
      { label = "录入持仓", run = editPosition },
      { label = "删除自选", run = removeSymbol },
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
    refreshOn = { "stock:refreshed", "stock:data", "index" },
    content = function()
      local st = stock.state()
      local list = buildRows(st)
      local tablePart = nil
      if #list > 0 then tablePart = tableWidget(list) end
      return widget.html(dom.div {
        class = "stock-panel",
        stock.ui and stock.ui.switcher() or nil,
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
  name = "Stock: 迁移旧数据到页面",
  icon = "move",
  run = function()
    stock.migrateLegacyData()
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
/* ---- 面板骨架 ---- */
.stock-toolbar {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.5rem;
}

.stock-tabs {
  display: flex;
  gap: 0.25rem;
}

.stock-tab {
  padding: 0.1rem 0.6rem;
  border: 1px solid var(--ui-border-color, #d0d0d0);
  border-radius: 999px;
  font-size: 0.85em;
  cursor: pointer;
  user-select: none;
}

.stock-tab-active {
  background: var(--ui-accent-color, #2b6cb0);
  border-color: var(--ui-accent-color, #2b6cb0);
  color: #fff;
}

.stock-switcher {
  display: flex;
  flex-wrap: wrap;
  gap: 0.2rem;
  padding-bottom: 0.25rem;
  border-bottom: 1px solid var(--ui-border-color, #e5e5e5);
}

.stock-switcher button {
  font-size: 0.78em;
  padding: 0.05rem 0.45rem;
  min-height: 1.5em;
}

.stock-section {
  display: flex;
  flex-direction: column;
  gap: 0.4rem;
}

.stock-section-head {
  display: flex;
  flex-wrap: wrap;
  align-items: baseline;
  gap: 0.5rem;
}

.stock-section-title {
  font-weight: 600;
}

.stock-actions {
  margin-left: auto;
  display: flex;
  gap: 0.3rem;
}

.stock-empty {
  padding: 0.6rem 0;
  opacity: 0.6;
  font-size: 0.9em;
}

.stock-link {
  cursor: pointer;
  text-decoration: underline dotted;
}

/* ---- 表格里的强调 ---- */
.stock-hot {
  color: #d64545;
  font-weight: 600;
}

.stock-nums {
  font-variant-numeric: tabular-nums;
}

/* ---- 新闻 ---- */
.stock-news {
  display: flex;
  flex-direction: column;
  gap: 0.35rem;
}

.stock-news-item {
  border-bottom: 1px solid var(--ui-border-color, #eee);
  padding-bottom: 0.35rem;
}

.stock-news-item > summary {
  cursor: pointer;
  display: flex;
  gap: 0.5rem;
  align-items: baseline;
}

.stock-news-time {
  flex: 0 0 5.5em;
  font-variant-numeric: tabular-nums;
  opacity: 0.6;
  font-size: 0.8em;
}

.stock-news-head {
  font-weight: 500;
}

.stock-news-body {
  margin-top: 0.35rem;
  font-size: 0.92em;
  line-height: 1.5;
  white-space: pre-wrap;
}

.stock-star { opacity: 0.45; }
.stock-star-hot { color: #d69a2d; }

/* ---- 财务表 ---- */
.stock-fintable-wrap {
  overflow-x: auto;
}

.stock-fintable {
  border-collapse: collapse;
  width: 100%;
  font-size: 0.85em;
  font-variant-numeric: tabular-nums;
}

.stock-fintable th,
.stock-fintable td {
  border-bottom: 1px solid var(--ui-border-color, #eee);
  padding: 0.25rem 0.5rem;
  text-align: right;
  white-space: nowrap;
}

.stock-fintable th:first-child,
.stock-fintable td:first-child {
  text-align: left;
}

/* ---- 卡片与图表 ---- */
.stock-card-grid-wide {
  grid-template-columns: repeat(auto-fill, minmax(11rem, 1fr));
}

.stock-card-wide {
  grid-column: 1 / -1;
}

.stock-card-meta {
  display: flex;
  flex-wrap: wrap;
  gap: 0.25rem;
  font-size: 0.8em;
  font-variant-numeric: tabular-nums;
}

.stock-card-source {
  font-size: 0.72em;
  opacity: 0.5;
}

.stock-spark,
.stock-candles {
  display: block;
  width: 100%;
  overflow: visible;
}

.stock-spark-line {
  fill: none;
  stroke: var(--ui-accent-color, #2b6cb0);
  stroke-width: 1.2;
  vector-effect: non-scaling-stroke;
}

.stock-bar-up { fill: #d64545; }
.stock-bar-down { fill: #2f9e5f; }

html[data-sb-scheme="dark"] .stock-bar-up { fill: #f27272; }
html[data-sb-scheme="dark"] .stock-bar-down { fill: #4ec97a; }

.stock-candle-up {
  fill: #fbe3e3;
  stroke: #d64545;
  stroke-width: 0.8;
}

.stock-candle-down {
  fill: #dff3e6;
  stroke: #2f9e5f;
  stroke-width: 0.8;
}

html[data-sb-scheme="dark"] .stock-candle-up { fill: #4a2020; stroke: #f27272; }
html[data-sb-scheme="dark"] .stock-candle-down { fill: #173a26; stroke: #4ec97a; }

.stock-axis {
  font-size: 9px;
  opacity: 0.55;
  fill: currentColor;
}

/* ---- 详情 ---- */
.stock-detail {
  display: flex;
  flex-direction: column;
  gap: 0.3rem;
}

.stock-detail-price {
  font-size: 1.4em;
  font-weight: 600;
  font-variant-numeric: tabular-nums;
}

.stock-detail-meta {
  display: flex;
  flex-wrap: wrap;
  gap: 0.75rem;
  font-size: 0.85em;
  opacity: 0.8;
  font-variant-numeric: tabular-nums;
}

.stock-valuation-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(12rem, 1fr));
  gap: 0.5rem;
}

.stock-valuation {
  border: 1px solid var(--ui-border-color, #e0e0e0);
  border-radius: 6px;
  padding: 0.4rem 0.5rem;
  font-variant-numeric: tabular-nums;
}
/* ---- 表格（自绘，不依赖 widgets.table） ---- */
.stock-table-wrap {
  overflow-x: auto;
}

.stock-table {
  border-collapse: collapse;
  width: 100%;
  font-size: 0.85em;
}

.stock-table th,
.stock-table td {
  border-bottom: 1px solid var(--ui-border-color, #eee);
  padding: 0.22rem 0.4rem;
  text-align: left;
  white-space: nowrap;
}

.stock-table th {
  font-weight: 600;
}

.stock-th-sortable {
  cursor: pointer;
  user-select: none;
}

.stock-td {
  font-variant-numeric: tabular-nums;
}

.stock-td-actions {
  width: 2.2rem;
  text-align: right;
}

.stock-row-more {
  padding: 0 0.3rem;
  line-height: 1.2;
}

.stock-table-filter {
  width: 100%;
  margin-bottom: 0.3rem;
  font-size: 0.8em;
}
```
