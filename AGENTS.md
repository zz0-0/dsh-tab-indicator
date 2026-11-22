# dsh-tab-indicator-plugin

> DSH web plugin：把 agent 运行 / 完成 / 等待回答放到浏览器标签页的标题和 favicon。
> 根文档闭集：`AGENTS.md` / `README.md` / `ARCHITECTURE.md`；`DECISIONS: 无`。

## 入口

- 入口命令：`direnv exec . npm test`

## 闸门

- pre-push：`.githooks/pre-push`（新 clone 后 `git config core.hooksPath .githooks`）。

## 指针

- 人读入口：[README.md](README.md)
- 架构：[ARCHITECTURE.md](ARCHITECTURE.md)

## 不要

- 不把 favicon 做成动画 / 逐帧重绘。
- 不轮询；只用 SSE + 2s reconciliation。
- waiting 标记要压过 running / done。
- 不出网、不读 API key。
