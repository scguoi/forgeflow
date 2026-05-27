---
tracker:
  kind: plane
  endpoint: "$PLANE_API_BASE_URL"
  api_key: "$PLANE_API_KEY"
  workspace_slug: "$PLANE_WORKSPACE_SLUG"
  project_id: "$PLANE_PROJECT_ID"
  project_identifier: "$PLANE_PROJECT_IDENTIFIER"
  assignee: "$PLANE_ASSIGNEE"
  active_states: ["Backlog", "Todo"]
  terminal_states: ["Done", "Cancelled", "Canceled"]
polling:
  interval_ms: 10000
workspace:
  root: "/workspaces"
worker:
  ssh_hosts:
    - "forgeflow-worker-1:22"
    - "forgeflow-worker-2:22"
  max_concurrent_agents_per_host: 2
agent:
  max_concurrent_agents: 4
  max_turns: 1
codex:
  command: "codex app-server"
  approval_policy: "never"
  thread_sandbox: "danger-full-access"
  turn_sandbox_policy:
    type: "dangerFullAccess"
  turn_timeout_ms: 600000
hooks:
  timeout_ms: 300000
  after_create: "git clone http://forgeflow:forgeflow123@gitea:3000/forgeflow/demo-app.git . && mkdir -p src/generated forgeflow-results"
  after_run: "set -a && . /etc/forgeflow/full-stack.env && set +a && PLANE_API_BASE_URL=http://plane-aio GITEA_REPOSITORY_URL=http://forgeflow:forgeflow123@gitea:3000/forgeflow/demo-app.git GITEA_PUBLIC_REPOSITORY_URL=http://10.10.118.194:3000/forgeflow/demo-app GITEA_API_BASE_URL=http://gitea:3000/api/v1 forgeflow-local-after-run"
observability:
  dashboard_enabled: true
server:
  host: "0.0.0.0"
  port: 4000
---
You are working on a local ForgeFlow full-stack work item: {{ issue.identifier }}.

This local environment uses real Plane for work item management, real Gitea for source control, and
Symphony with SSH Codex workers for execution.

Task title: {{ issue.title }}

Task description:
{% if issue.description %}
{{ issue.description }}
{% else %}
No description provided.
{% endif %}

Make a concrete repository change that demonstrates the task was handled. Keep the change small and
deterministic. For this demo, create or update files under `src/generated/` using the Plane work item
identifier in the file name, and include a short Markdown note under `forgeflow-results/`.

Do not commit changes. The worker after-run hook will commit, push a branch, create a Gitea pull
request, and update the Plane work item.
