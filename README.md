# A 股自选行情 · SilverBullet 版

SilverBullet 里的 A 股自选行情面板，数据来自你自部署的 [AKTools](https://aktools.akfamily.xyz/)。

这个目录只属于本仓库的 `silverbullet` 分支。**不要合并回 `master`**：两个分支的产物、构建和发布方式完全不同，互不共享代码。

## 文件

```
silverbullet/
  Stock.md                    入口页（内嵌面板 + 使用说明）
  Library/Stock/
    Setup.md                  配置项（Workbench → Configuration → 行情）
    Api.md                    AKTools 请求、字段归一化、持仓计算、快照缓存
    View.md                   右栏视图、表格、命令
    Style.md                  样式
```

复制 `silverbullet/` 下的内容到空间根目录即可，即空间里出现 `Stock.md` 和 `Library/Stock/*.md`。

## 安装

1. 把本目录内容复制到 SilverBullet 空间根目录
2. 运行命令 **System: Reload**（或刷新页面）
3. 打开 **Stock** 页面，或运行 **Stock: 打开自选行情** 把面板挂到右栏
4. 在 **Workbench → Configuration → 行情** 填写 **AKTools 服务地址**

## 配置

| 配置项 | 说明 |
|---|---|
| AKTools 服务地址 | 例如 `http://127.0.0.1:8080`。留空时不发任何请求 |
| 访问令牌 | 服务开启鉴权时填写，请求带 `Authorization: Bearer <token>` |
| 红涨绿跌 | 关掉即为绿涨红跌 |
| 隐藏持仓信息 | 持仓、成本、市值、盈亏显示为 `****` |

自选列表、持仓、上次行情快照存在 **本机** 的 `clientStore`（不随空间同步，也不参与任何网络请求）：

- `stock.symbols`、`stock.positions`、`stock.snapshot`

访问令牌存在 `Library/Config`（明文，随空间同步）。介意的话可以留空，改在 AKTools 侧放行内网。

## 命令

| 命令 | 作用 |
|---|---|
| **Stock: 刷新自选行情** | 拉取股票 / ETF / 指数三类行情（按需只拉用到的源） |
| **Stock: 添加自选** | 输入 6 位股票/ETF 代码，或 `sh000001` 形式的指数 |
| **Stock: 打开自选行情** | 打开右栏视图（`view.define` 自动注册） |
| **Stock: 隐藏/显示持仓信息** | 切换 `****` 脱敏 |

表格行尾的 ⋯ 菜单提供 **录入持仓** 与 **删除自选**。

## 与 Obsidian 版的差异

已实现：

- 大盘速览（8 个主要指数 + 两市成交额 + 涨跌家数）
- 自选行情（股票 / ETF / 指数），手动刷新
- 持仓录入、浮动盈亏、总市值与总盈亏
- 隐藏持仓信息（脱敏）
- 请求日志（面板底部折叠区）
- 部分数据源失败时其余照常显示，失败原因显示在面板顶部
- 只缓存自选与大盘用得到的行，不把全市场 5000+ 条留在内存

尚未实现（Obsidian 版有）：

- 详情弹窗：K 线、资金流向、个股新闻、基本面
- 板块行情、涨停情绪、人气榜、龙虎榜
- 财联社快讯、新闻联播、财经日历
- 宏观速览、全球市场（港股 / 期货 / 黄金）

这些都可以按同样的模式加：在 `Api.md` 里加请求与归一化函数，在 `View.md` 里加一个 `view.define`（`dock = "modal"` 即可当弹窗）或面板分区。K 线建议用 `widget.sandbox` + `loadJsByUrl` 引 lightweight-charts，数据直接用已经拿到的日线。

## 已知限制

- **没有定时刷新**：SilverBullet 没有常驻定时器，页面关掉就不再运行。行情按需手动拉取，和原插件的定位一致。
- **请求走 SilverBullet 服务端**：`net.proxyFetch` 由服务端转发，所以 SB 服务器必须能访问 AKTools；好处是不用处理 CORS。
- **刷新是串行的**：三类数据源依次请求，最慢的情况下要等全部返回。单个源失败不影响其它源。
- **首次渲染依赖缓存**：刷新后快照存本机，重新打开页面直接显示上次结果，不会自动请求。
- **视图 API 仍是实验性**：`view.define` 在当前文档标为 `maturity/experimental`，升级 SilverBullet 后如有字段变化，改 `View.md` 即可。

## 调试

- **Workbench → Console** 里可以直接执行 `stock.marketSession()`、`stock.api("index_zh_spot_sina")` 之类的表达式
- 面板底部的 **请求日志** 记录最近 50 次调用（接口名、耗时、条数、错误）
- 服务地址未配置时不会发请求，面板会提示先配置
