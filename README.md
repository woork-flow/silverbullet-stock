# A 股自选行情 · SilverBullet 版

SilverBullet 的 A 股行情面板，数据来自你自部署的 [AKTools](https://aktools.akfamily.xyz/)。

独立仓库，与 Obsidian 插件（[obsidian-stock](https://github.com/woork-flow/obsidian-stock)）互不共享代码。

## 文件

```
Library/Stock.md            主库：配置 + 数据层 + 共享 UI + 自选面板 + 样式
Library/Stock/Boards.md     板块行情 + 成分股
Library/Stock/Market.md     涨停池 / 人气榜 / 龙虎榜
Library/Stock/News.md       财联社快讯 / 新闻联播 / 财经日历
Library/Stock/Detail.md     个股详情（K 线、资金流、新闻、估值、财务）
Library/Stock/Macro.md      宏观速览
Library/Stock/Global.md     全球市场
Stock.md                    可选入口页（只在手动复制时存在）
```

SilverBullet 的 library 以页面为单位：主页面用 frontmatter 的 `requires` 引用其余 6 个页面，安装主库时会一并装好。共享 UI 固定放在主页面里，不再单独成页。

## 安装

在空间里运行 **Library: Install**，URI 填：

```
github:woork-flow/silverbullet-stock/Library/Stock.md
```

格式是 `github:owner/repo@branch/path`，省略 `@branch` 时走默认分支 `main`。等价写法：

```
https://github.com/woork-flow/silverbullet-stock/blob/main/Library/Stock.md
```

安装后：

- 7 个页面落到 `Library/Stock*`，脚本和样式全局生效
- 命令 **Stock: 打开自选行情** 把面板挂到右栏，`stock.ui.switcher()` 里也有其它面板的入口
- 更新：**Library: Update**（会覆盖本地修改）。`requires` 里的页面需要各自 Update 一次
- 卸载：**Library: Remove**（按提示先卸主库，再卸子页面）

仓库如果是私有的，需要先让 SilverBullet 拿到 GitHub 令牌（`config.set("github.token", "...")`）。

## 配置

**Workbench → Configuration → 行情**

| 配置项 | 说明 |
|---|---|
| AKTools 服务地址 | 例如 `http://127.0.0.1:8080`。留空时不发任何请求 |
| 访问令牌 | 服务开启鉴权时填写，请求带 `Authorization: Bearer <token>` |
| 红涨绿跌 | 关掉即为绿涨红跌 |
| 隐藏持仓信息 | 持仓、成本、市值、盈亏显示为 `****` |

## 数据放在哪

| 数据 | 位置 | 随空间同步 | 外部工具 / agent 可改 |
|---|---|---|---|
| 自选列表 | 页面 `Stock/Watchlist` 的 `stock-codes` 块 | 是 | **是**（改文件即可） |
| 持仓（数量、成本） | 同一页面的 `stock-positions` 块 | 是 | **是** |
| 上次行情快照 | 内存 + 本机 `clientStore` | 否 | 否 |
| 服务地址 / 令牌 / 开关 | `Library/Config` | 是 | 是（注意令牌是明文） |

页面格式（插件只改这两个代码块，其余内容保留）：

~~~markdown
# 自选与持仓

```stock-codes
600000
510300
sh000001
```

```stock-positions
600000 1000 10.25
510300 2000 4.10
```
~~~

- `stock-codes`：每行一个代码，`#` 或 `--` 开头的行忽略
- `stock-positions`：每行 `代码 数量 成本价`，空格分隔；数量、成本必须为正数才生效
- 用 UI 的 **Stock: 添加自选** / **删除自选** / **录入持仓** 时，插件会自动改写对应代码块
- 外部工具改了文件后，面板收到空间索引变化会自动重绘，新代码显示为「待刷新」，再点刷新即可
- 旧版本存在 `clientStore` 里的数据：页面还不存在时照常沿用，**加/删一次**就会写到页面上；想立刻搬过去运行命令 **Stock: 迁移旧数据到页面**
  - 迁移做的是并集去重：页面里已有的顺序不变，旧的追加在后面
  - 写成功后才删除 `clientStore` 里的旧 key；写失败会保留旧数据并提示
  - 页面里已经有对应代码块时以页面为准，`clientStore` 只在页面缺失时兜底

持仓现在也跟着空间同步了。如果介意数量、成本出现在同步内容里，把 `stock-positions` 块从页面里删掉即可，插件会回退到本机 `clientStore`（旧数据还在的话）。想彻底只留本机、不再写入页面，告诉我，我把持仓改成可配置的存储位置。

## 功能

| 面板 | 命令 | 数据源 |
|---|---|---|
| 自选 + 大盘 | **Stock: 打开自选行情** | 新浪（股票 / ETF / 指数） |
| 板块 | **Stock: 板块行情** | 同花顺（行情）+ 东财（成分股） |
| 涨停池 | **Stock: 涨停池** | 东财涨停池（自动回退最近交易日） |
| 人气榜 | **Stock: 人气榜** | 东财 |
| 龙虎榜 | **Stock: 龙虎榜** | 东财（近 10 天） |
| 快讯 | **Stock: 快讯** | 财联社电报 + 新闻联播 |
| 财经日历 | **Stock: 财经日历** | 百度股市通（过去 2 天 ~ 未来 7 天） |
| 宏观 | **Stock: 宏观速览** | 东财 / 中债 / 上交所 / 统计局 / 海关 / 金十 |
| 全球 | **Stock: 全球市场** | 新浪（全球指数、港股、期货）+ 上金所 |
| 个股详情 | 表格行尾 ⋯ → **详情** | 东财 K 线 / 资金流 / 新闻 + 百度估值 + 新浪财务 |

各面板都是独立视图（`view.define`），默认开在**右侧栏**，和自选共用同一个位置：点面板顶部的切换条就像换页签，打开另一个会顶掉当前的，关掉后前一个回来。停靠菜单里也可以把某个面板移到左栏、底部或弹窗。每个分区有自己的刷新按钮，单个接口失败只影响该分区。

行情只在手动刷新时请求，没有定时任务。

## 与 Obsidian 版的差异

- 详情、板块、涨停、人气、龙虎榜、快讯、日历、宏观、全球都已覆盖
- Obsidian 版的「页签」在这里拆成独立视图 + 一个切换条
- 龙虎榜不做按日期折叠分组，改成可按「上榜日」排序筛选的扁平表
- 板块成分股也在侧栏里打开，行尾 ⋯ 可一键加自选
- 图表全部是内联 SVG（迷你走势、正负柱、K 线），不加载第三方脚本

## 已知限制

- **没有定时刷新**：页面关掉就不再运行。
- **请求走 SilverBullet 服务端**：`net.proxyFetch` 由服务端转发，SB 服务器必须能访问 AKTools；好处是无需处理 CORS。
- **刷新是串行的**：Space Lua 没有并行请求，全球市场（12 个指数 + 15 个期货 + 6 个黄金请求）和大盘宏观（13 个接口）第一次刷新会明显慢一些，通常几秒到十几秒。
- **主页面 + 6 个子页面**：手动复制时要保持 `Library/Stock/` 目录结构，否则 `requires` 和面板都可能加载不到。
- **视图 API 仍是实验性**：`view.define` 在当前文档标为 `maturity/experimental`，升级 SilverBullet 后如有字段变化，改相应页面即可。

## 调试

- **Workbench → Console** 里可以直接执行 `stock.marketSession()`、`stock.api("index_zh_spot_sina")`、`stock.cached("macro")`
- 自选面板底部的 **请求日志** 记录最近 50 次调用（接口名、耗时、条数、错误）
- 服务地址未配置时不会发请求，面板会提示先配置
