# ForgeFlow

ForgeFlow 是一个面向企业内部研发流程的开源智能工程平台实验项目。

当前目标不是替代开发者，而是把“项目管理、代码托管、智能执行、结果审查”串成一个可以本地体验的端到端工作流：

```text
Plane work item -> Symphony orchestration -> Codex worker execution -> Gitea pull request -> Plane result tracking
```

## 项目目标

ForgeFlow 希望提供一套可自托管、可审计、可替换组件的研发自动化底座：

- 使用 Plane 管理需求、任务和状态。
- 使用 Gitea 托管代码、分支、提交和 Pull Request。
- 使用 Symphony 编排智能任务、worker、重试和可观测性。
- 使用 Codex worker 在隔离运行环境中完成实际代码修改。

第一个里程碑是本地可运行的 MVP：

```text
Plane Backlog/Todo -> Symphony run -> Gitea PR -> Plane Done -> Symphony dashboard history
```

## 仓库职责

这个仓库是 ForgeFlow 的总控仓库，负责组织整体方案，而不是直接承载 Plane、Gitea、Symphony 的全部源码。

它包含：

- 本地完整体验环境的 Docker Compose 配置。
- Plane、Gitea、Symphony、Codex worker 的集成脚本。
- 本地演示工作流。
- 架构说明和开发文档。
- 与三个上游 fork 的兼容约定。

核心改动通常发生在这些 fork 中：

- Gitea fork: <https://github.com/scguoi/gitea>
- Plane fork: <https://github.com/scguoi/plane>
- Symphony fork: <https://github.com/scguoi/symphony>

## 文档

- [使用指南](docs/usage.zh-CN.md)
- [本地开发和体验指南](docs/local-development.zh-CN.md)
- [架构介绍](docs/architecture.zh-CN.md)
- [本地全栈环境备忘](docs/local-full-stack.md)

## 快速体验

前提：本机已经安装 Docker，并且当前目录的同级目录存在 `gitea`、`plane`、`symphony` 三个 fork 仓库。

```sh
scripts/local-full-stack up
scripts/local-full-stack bootstrap-plane
scripts/local-full-stack start
scripts/local-full-stack create-task
```

打开：

- Plane: <http://localhost>
- Gitea: <http://localhost:3000>
- Symphony Dashboard: <http://localhost:4001>

默认本地账号：

- Plane: `forgeflow@example.com` / `ForgeFlow123!`
- Gitea: `forgeflow` / `forgeflow123`
