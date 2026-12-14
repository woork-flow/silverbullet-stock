# AKTools 数据层

行情请求、字段归一化、持仓计算与快照缓存。所有网络请求都经过 `net.proxyFetch`，由 SilverBullet 服务端转发，避免浏览器跨域限制。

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
