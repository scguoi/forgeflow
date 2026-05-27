# ForgeFlow 使用指南

这份文档面向第一次体验 ForgeFlow 的使用者，说明启动后应该在哪里创建任务、在哪里观察执行、在哪里审查代码结果。

## 一句话理解

ForgeFlow 的使用方式是：

```text
在 Plane 写清楚任务 -> Symphony 自动调度 worker 执行 -> 在 Gitea 查看 Pull Request -> 回到 Plane/Symphony 看状态和结果
```

人仍然负责定义任务、审查结果、决定是否合并代码。ForgeFlow 负责把任务交给智能 worker，并把执行结果沉淀到项目管理和代码审查系统里。

## 访问入口

本地 MVP 启动后，主要使用三个页面：

| 系统 | 地址 | 用途 |
| --- | --- | --- |
| Plane | <http://localhost> | 创建任务、查看任务状态、查看任务评论 |
| Gitea | <http://localhost:3000> | 查看代码仓库、分支、Pull Request 和 diff |
| Symphony Dashboard | <http://localhost:4001> | 查看执行状态、完成历史、PR 链接和 patch 输出 |

默认账号：

| 系统 | 账号 | 密码 |
| --- | --- | --- |
| Plane | `forgeflow@example.com` | `ForgeFlow123!` |
| Gitea | `forgeflow` | `forgeflow123` |

## 使用流程

### 1. 确认环境已启动

如果你只是使用已有的本地环境，先打开：

- <http://localhost>
- <http://localhost:3000>
- <http://localhost:4001>

如果页面打不开，让维护者在 `forgeflow` 仓库中执行：

```sh
scripts/local-full-stack status
```

### 2. 在 Plane 创建任务

进入 Plane：

1. 打开 <http://localhost>。
2. 登录 `forgeflow@example.com`。
3. 进入 workspace `ForgeFlow`。
4. 进入项目 `ForgeFlow Demo`。
5. 点击 `New work item`。
6. 写一个明确的任务标题。
7. 在描述里写清楚希望 worker 修改什么。

当前 MVP 会自动处理 `Backlog` 和 `Todo` 状态的 work item。新建任务默认进入 `Backlog`，通常不需要额外调整。

一个适合演示的任务示例：

```text
标题：Create a hello world readme file

描述：
Create src/generated/hello-world.md with a short hello world note.
Also create forgeflow-results/hello-world-result.md to summarize what changed.
```

### 3. 在 Symphony 观察执行

打开 Symphony Dashboard：

<http://localhost:4001>

你会看到：

- `Running`：当前正在执行的任务数量。
- `Retrying`：等待重试的任务数量。
- `Blocked`：需要人工处理的任务数量。
- `Total tokens`：累计 token 使用量。
- `Running sessions`：正在执行的任务会出现在这里。
- `Completed results`：执行完成的任务会出现在这里。

如果任务刚创建，可以等待 10 秒左右。当前默认轮询间隔是 10 秒。

### 4. 查看任务结果

任务完成后，在 Symphony Dashboard 的 `Completed results` 区域查看：

- Plane work item 编号，例如 `FF-3`。
- 任务标题。
- 当前状态。
- `Tracker` 链接，跳回 Plane 任务。
- `Pull request` 链接，跳到 Gitea PR。
- commit 短 SHA。
- changed files。
- patch 和中间输出。

### 5. 在 Gitea 审查代码

打开 Gitea PR 列表：

<http://localhost:3000/forgeflow/demo-app/pulls>

进入对应 Pull Request 后重点看：

- `Files Changed`：确认代码改动是否符合任务要求。
- commit 信息。
- 生成的结果文件。

当前 MVP 默认不会自动合并 PR。人需要自己决定是否接受、修改或关闭。

### 6. 回到 Plane 查看状态

任务完成后，Plane work item 会被更新到 `Done`。

在 Plane 里可以看到：

- work item 状态变化。
- ForgeFlow 写入的执行结果评论。
- Gitea PR 链接。
- commit 信息和 patch 摘要。

## 用命令创建演示任务

如果不想手动点 Plane，也可以在 `forgeflow` 仓库中执行：

```sh
scripts/local-full-stack create-task \
  "Create a ForgeFlow smoke file" \
  "Create src/generated/forgeflow-smoke.txt and add a Markdown result file under forgeflow-results/."
```

然后打开：

- Symphony Dashboard: <http://localhost:4001>
- Gitea PR 列表: <http://localhost:3000/forgeflow/demo-app/pulls>
- Plane 项目: <http://localhost>

## 什么任务适合当前 MVP

当前 MVP 适合：

- 创建小文件。
- 修改文档。
- 添加简单示例代码。
- 做可验证的小范围代码改动。
- 演示从任务到 PR 的完整链路。

当前 MVP 不适合：

- 大规模重构。
- 需要复杂交互确认的任务。
- 需要访问外部私有系统的任务。
- 需要生产级权限隔离的任务。
- 直接自动合并代码。

## 任务写法建议

为了让 worker 更稳定地执行，任务描述应该：

- 明确要改哪些文件或目录。
- 明确期望产出。
- 避免一句话过于抽象。
- 把验收标准写清楚。
- 一次只要求一个小目标。

较好的任务：

```text
Create docs/example-api.md.
Describe three demo API endpoints for the local ForgeFlow demo.
Keep the file under 80 lines.
```

不好的任务：

```text
优化一下项目。
```

## 常见问题

### 创建任务后为什么没有立刻执行？

Symphony 默认每 10 秒轮询一次 Plane。创建任务后可以等一小会儿，再看 Symphony Dashboard。

### 为什么 Plane 页面本身有时比较慢？

当前本地环境使用 Plane AIO 镜像，资源占用较高，issue 详情页也会有较多轮询请求。Symphony 的完成历史已经改为读取本地执行历史文件，避免每次刷新都同步查询 Plane 评论。

### 为什么任务完成后代码不是直接合并？

ForgeFlow 的默认策略是“生成 PR，由人审查”。这样更适合企业研发流程，也方便保留审计记录。

### Codex worker 使用的是哪里的授权？

本地脚本会把宿主机的 `~/.codex/auth.json` 复制到 `forgeflow/.local/codex-home/`，worker 容器通过这个本地副本使用 Codex。该目录不会提交到 GitHub。

### 如何停止环境？

在 `forgeflow` 仓库中执行：

```sh
scripts/local-full-stack down
```

如果要删除所有本地 Docker volume 并重新初始化：

```sh
scripts/local-full-stack reset
```
