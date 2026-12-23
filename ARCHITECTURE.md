# dsh-tab-indicator-plugin · architecture

> DSH web plugin：把 agent 运行 / 完成 / 等待回答放到浏览器标签页的标题和 favicon。`README.md` 是人读入口；这里放不变量、块和状态规则。

## 不变量

- favicon 静态：只在 running 数量、running/done 状态或 waiting 状态变化时重绘；不逐帧动画。
- 不轮询：host 推 SSE 全量快照；2 秒 reconciliation 修补插件重载期间漏掉的转换。
- waiting 标记压过 running / done：标题前缀 `?`，favicon 琥珀问号；问题被回答 / 取消前一直保留。
- 本地 only：不出网、不读 DeepSeek API key。
- 浏览器只访问本地 DSH server。

## 块

| 块 | 文件 | 做什么 |
|---|---|---|
| Host | `lib/index.js` | 跟踪 root agents、发 SSE 快照、提供 `GET /dsh-tab-indicator/events` 和 `GET /dsh-tab-indicator/client.js`、注入 client |
| Browser | `client.js` | 注入 DSH 首页；消费 SSE、改标题、在 64×64 canvas 上画 count/check 徽章 |
| 载体 | `AGENTS.md`、`ARCHITECTURE.md`、`README.md`、`README.zh.md`、`LICENSE` | 人读入口与架构卡片 |
| 构建 | `package.json`、`cordis.patch.yml` | 包声明 / bundle patch |
| 资产 | `assets/` | README 截图 |
| 测试 | `test/` | host / client 测试 |
| 文档 | `docs/` | 架构视图 / 文档 |

Bundle：`package.json` 的 `dsh.bundle.patch = ./cordis.patch.yml` 把 `dsh-tab-indicator` 插进 web profile。

## 状态流

```text
GET /dsh-tab-indicator/events   text/event-stream
data: {"type":"state","running":1,"waiting":0,"sessions":["…"],"at":…}
```

- `ctx.agents.list()` 给已经运行的 agent 播种。
- `agent/status`（`idle` / `running`）和 `agent/disposed` 保持当前。
- 2 秒对 `ctx.agents.list()` 的核对修补漏掉的转换，移除已不在运行的 session。
- SSE 与 client 脚本路由显式声明 `auth: 'required'`，由 0.4 的 `webServer` 路由层校验浏览器凭据。
- `ctx.webServer.tapIndex` 插入 `<script defer src="/dsh-tab-indicator/client.js?v=1">`。

## 等待回答

浏览器监听 `data-question-key`（`ask_user_question` 卡）和 `data-approval-key`（审批卡），以及侧栏 `data-state="warning"` 的 Session 行。host 在 SSE 里加 `waiting` 计数：定时问题来自 `userQuestions` projection，阻塞问题 / 审批来自 waterfall 生命周期。侧栏信号覆盖「等待的会话不是当前打开的」，host 信号覆盖所有 root Session。

## Why the favicon is static

Chrome treats every `<link rel="icon">` href change as a fresh favicon load. Its
own loading indicator — including the one on the bookmark bar — restarts for
each load, so a continuously animated favicon makes the bookmark icon churn.
Chrome has no native animated favicon (GIF favicons show the first frame only,
and SVG/CSS animation is ignored), so there is no way to animate the icon
without that reload behavior. A static badge is the deliberate trade-off.

## 接口

- Host → 浏览器：`GET /dsh-tab-indicator/events`（SSE 全量快照）、`GET /dsh-tab-indicator/client.js`（注入脚本）。
- 事件：`ctx.agents.list()`、`agent/status`、`agent/disposed`；2 秒 reconciliation 补漏。
- DOM 信号：`data-question-key`、`data-approval-key`、侧栏 `data-state="warning"`（waiting 计数）。
- 注入：`ctx.webServer.tapIndex` 插 `<script defer src="/dsh-tab-indicator/client.js?v=1">`。

## 边界

- 只跟踪 **turn-level**：超出 turn 的后台 job 不算。
- Web-profile 插件：要 `webServer` 和 `agents`。
- 关掉问题卡不会清标记；host 和侧栏仍报到回答 / 取消为止。
- favicon 是 `data:image/png`；部署加 CSP 时 `img-src` 要允许 `data:`。
- 完全关闭的浏览器什么都看不到。
