# ForgeFlow 架构介绍

ForgeFlow 的核心思路是把项目管理、代码托管和智能执行解耦，每个组件保持独立职责，通过清晰的 API 和事件结果串联起来。

## 总体架构

```text
                 ┌────────────────────┐
                 │       Plane         │
                 │ work item / state   │
                 └─────────┬──────────┘
                           │ poll / update
                           ▼
                 ┌────────────────────┐
                 │      Symphony       │
                 │ orchestrator / UI   │
                 └─────────┬──────────┘
                           │ SSH task dispatch
          ┌────────────────┴────────────────┐
          ▼                                 ▼
┌────────────────────┐            ┌────────────────────┐
│   Codex worker 1   │            │   Codex worker 2   │
│ isolated runtime   │            │ isolated runtime   │
└─────────┬──────────┘            └─────────┬──────────┘
          │ git clone / push                 │ git clone / push
          └────────────────┬────────────────┘
                           ▼
                 ┌────────────────────┐
                 │       Gitea         │
                 │ repo / branch / PR  │
                 └────────────────────┘
```

## 组件职责

### Plane

Plane 是任务入口和状态系统。

它负责：

- 维护 workspace、project、work item。
- 让人创建、拆分、描述任务。
- 承载任务状态，例如 `Backlog`、`Todo`、`Done`。
- 保存执行结果评论和人工审查上下文。

在 MVP 中，Symphony 通过 Plane API 轮询 `Backlog` 和 `Todo` 任务。

### Symphony

Symphony 是智能编排层。

它负责：

- 从 Plane 拉取待执行任务。
- 根据工作流选择可用 worker。
- 通过 SSH 把任务分发到 worker。
- 记录运行状态、阻塞状态、token 使用情况。
- 提供 dashboard，让人观察当前运行情况和历史结果。

当前实现里，Symphony 和具体编程工具解耦。Codex 只是 worker 上可用的一种执行器，后续可以替换或扩展为其他 agent。

### Codex worker

Codex worker 是实际干活的执行节点。

它负责：

- 接收 Symphony 下发的任务。
- 克隆目标 Gitea repository。
- 调用 Codex 修改代码。
- 运行 after-run hook。
- 把结果提交回 Gitea。

worker 可以横向扩展。一个部署中可以注册多个 worker，每个 worker 也可以根据资源能力运行多个任务。

### Gitea

Gitea 是代码托管和审查系统。

它负责：

- 保存 repository。
- 接收 worker 推送的分支。
- 创建 Pull Request。
- 让人查看 diff、评论和合并代码。

ForgeFlow 不让智能执行直接绕过代码审查。默认路径是生成 PR，由人或后续策略决定是否合并。

## 当前 MVP 数据流

```text
1. 人在 Plane 创建 work item
2. Symphony 轮询 Plane API
3. Symphony 锁定一个待执行 work item
4. Symphony 通过 SSH 调用 worker
5. Worker 克隆 Gitea demo repository
6. Codex 根据 work item 描述修改代码
7. Worker 提交 commit 并推送分支
8. Worker 调用 Gitea API 创建 Pull Request
9. Worker 调用 Plane API 写入结果评论并更新状态为 Done
10. Worker 写入本地 execution history
11. Symphony Dashboard 读取 execution history 展示完成结果
```

## 为什么执行历史不直接每次查 Plane

早期版本的 dashboard 每次刷新都会同步查询 Plane 已完成任务和评论。这个路径在本地实测会导致 `/api/v1/state` 响应超过 20 秒，页面表现为长时间转圈。

当前 MVP 改为：

- worker 执行完成后写入本地 JSONL 历史文件。
- Symphony Dashboard 从本地历史文件读取 `Completed results`。
- Plane 仍然保存任务状态和结果评论，作为项目管理侧的事实记录。

这样做的好处：

- dashboard 刷新速度稳定。
- Plane 压力更小。
- 执行结果可以独立归档。
- 后续容易替换为数据库或事件总线。

## 部署边界

当前本地环境全部通过 Docker Compose 启动：

- Plane AIO 和依赖服务。
- Gitea。
- Symphony orchestrator。
- 两个 Codex SSH worker。
- Plane public nginx proxy。

生产化时建议拆分为：

- Plane 独立部署。
- Gitea 独立部署。
- Symphony orchestrator 独立部署。
- worker 池独立部署，可跨机器扩展。
- 执行历史进入数据库或日志系统。
- 凭证进入密钥管理系统。

## 后续演进方向

短期：

- 改善 dashboard 的执行过程细节展示。
- 增加任务失败、重试、阻塞和人工确认流程。
- 固化本地体验脚本和测试脚本。
- 把局域网 IP、端口、账号等配置参数化。

中期：

- worker 注册和心跳机制。
- 任务队列和并发控制。
- Gitea webhook 反向同步 PR 状态到 Plane。
- Plane work item 与 PR 的双向链接。
- 更完整的审计日志。

长期：

- 支持多租户。
- 支持企业权限模型。
- 支持多种 agent runtime。
- 支持更强的沙箱隔离。
- 支持策略化审批和自动合并。
