# 配置

A 股自选行情的配置项。改完后可在 **Workbench → Configuration → 行情** 中看到。

```space-lua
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
