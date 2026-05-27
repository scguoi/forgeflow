# ForgeFlow 本地开发和体验指南

本文档说明如何在本机启动 ForgeFlow MVP，并完成一次从 Plane 创建任务到 Gitea 生成 Pull Request 的端到端体验。

## 目录结构

建议把四个仓库放在同一个父目录下：

```text
2026-05-26-openai-symphony/
  forgeflow/   # 总控仓库：文档、Docker Compose、集成脚本、演示工作流
  gitea/       # Gitea fork：代码托管能力
  plane/       # Plane fork：项目管理能力
  symphony/    # Symphony fork：智能编排能力
```

当前本地 MVP 主要依赖 `forgeflow` 和 `symphony`：

- `forgeflow` 提供本地启动脚本、Docker Compose 和工作流文件。
- `symphony` 提供 orchestrator、dashboard、worker 镜像构建上下文。
- `gitea` 和 `plane` 当前优先使用官方镜像跑通体验，fork 仓库用于后续产品化改造。

## 前置条件

本地需要准备：

- Docker Desktop。
- Git。
- 可以正常使用的 Codex 本地登录信息，通常位于 `~/.codex/auth.json`。
- 可用的 SSH 公钥，默认读取 `~/.ssh/id_rsa.pub`。

本地启动脚本会把 Codex 认证信息复制到 `forgeflow/.local/codex-home/`，供 worker 容器使用。该目录被 `.gitignore` 忽略，不应提交到 GitHub。

## 启动完整体验环境

在 `forgeflow` 仓库根目录执行：

```sh
scripts/local-full-stack up
```

这个命令会启动：

- Plane AIO。
- Plane 依赖的 PostgreSQL、Redis、RabbitMQ、MinIO。
- Gitea。
- 两个 Codex SSH worker。
- Plane 的本地访问代理。

启动后可以打开：

- Plane: <http://localhost>
- Gitea: <http://localhost:3000>

如果需要从局域网其他设备访问，需要使用当前机器的局域网 IP，并确认 `docker-compose.full-local.yml` 里的 Plane public URL 和代理配置一致。

## 初始化 Plane

首次启动后执行：

```sh
scripts/local-full-stack bootstrap-plane
```

该命令会自动创建：

- Plane 账号：`forgeflow@example.com` / `ForgeFlow123!`
- Workspace：`forgeflow`
- Project：`ForgeFlow Demo`
- Project identifier：`FF`
- Plane API token

生成的 API token 会写入：

```text
.local/full-stack.env
```

这个文件包含本地密钥，已经被忽略，不要提交。

## 启动 Symphony

Plane 初始化完成后执行：

```sh
scripts/local-full-stack start
```

打开：

- Symphony Dashboard: <http://localhost:4001>
- Plane: <http://localhost>
- Gitea demo repository: <http://localhost:3000/forgeflow/demo-app>

## 创建一个演示任务

可以通过脚本创建任务：

```sh
scripts/local-full-stack create-task \
  "Create a ForgeFlow smoke file" \
  "Create src/generated/forgeflow-smoke.txt and add a Markdown result file under forgeflow-results/."
```

也可以直接在 Plane 页面中创建 work item。当前工作流会处理 `Backlog` 和 `Todo` 状态的任务。

## 预期执行流程

一次成功的任务会经历：

1. Plane 中出现新的 work item。
2. Symphony 轮询到该 work item。
3. Symphony 选择一个 SSH worker。
4. Worker 从 Gitea 克隆 demo repository。
5. Codex 在 worker 中修改代码。
6. after-run hook 提交代码、推送分支、创建 Gitea Pull Request。
7. after-run hook 在 Plane work item 下写入结果评论，并把任务移动到 `Done`。
8. Symphony Dashboard 的 `Completed results` 区域显示执行历史、PR 链接、变更文件和 patch 输出。

## 常用命令

查看容器状态：

```sh
scripts/local-full-stack status
```

查看 Symphony 日志：

```sh
scripts/local-full-stack logs symphony
```

查看 worker 日志：

```sh
scripts/local-full-stack logs forgeflow-worker-1
```

停止环境：

```sh
scripts/local-full-stack down
```

删除本地 Docker volume 并重新开始：

```sh
scripts/local-full-stack reset
```

## 本地数据和安全边界

以下目录只用于本地运行，不应提交：

```text
.local/full-stack.env
.local/codex-home/
.local/execution-history/
```

当前 MVP 为了在 Docker Desktop 中跑通 worker，Codex worker 使用了较宽松的本地执行权限。生产化时需要补齐：

- worker 沙箱隔离。
- 任务级权限控制。
- 审计日志。
- 凭证最小化挂载。
- 多租户隔离。
- PR 合并前的人审策略。

## 开发建议

总控集成改动优先放在 `forgeflow`：

- Docker Compose。
- 启动脚本。
- 本地工作流。
- 文档和架构决策。

编排能力改动放在 `symphony`：

- Plane tracker 集成。
- SSH worker runtime。
- Dashboard 可观测性。
- 任务结果采集。

Plane 和 Gitea 的改动应该更谨慎，优先通过 API 和配置完成集成。只有当产品体验确实需要深度改造时，再修改对应 fork。
