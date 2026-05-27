# Local Full-Stack Experience

This environment runs a local ForgeFlow stack with:

- Plane Community Edition for work item management.
- Gitea for source control and pull requests.
- Symphony as the orchestrator.
- Two SSH Codex worker containers.

## Start Infrastructure

```sh
scripts/local-full-stack up
```

Open:

- Plane: <http://localhost>
- Gitea: <http://localhost:3000>

Plane AIO still listens on <http://localhost:8080> for direct debugging. Use <http://localhost>
for the demo because Plane generates redirects against `http://localhost`.
If you open the admin setup route directly, use the trailing slash: <http://localhost:8080/god-mode/>.

Gitea is bootstrapped automatically:

- Username: `forgeflow`
- Password: `forgeflow123`
- Repository: <http://localhost:3000/forgeflow/demo-app>

## Bootstrap Plane

Plane can be bootstrapped locally without manual UI setup:

```sh
scripts/local-full-stack bootstrap-plane
```

This creates:

- Plane account: `forgeflow@example.com` / `ForgeFlow123!`
- Workspace: `forgeflow`
- Project: `ForgeFlow Demo` with identifier `FF`
- Default Plane states, including `Todo` and `Done`
- Local API token written to `.local/full-stack.env`

The generated environment file contains:

```env
PLANE_API_KEY=...
PLANE_WORKSPACE_SLUG=forgeflow
PLANE_PROJECT_ID=...
PLANE_PROJECT_IDENTIFIER=FF
PLANE_ASSIGNEE=
```

## Start Symphony

```sh
scripts/local-full-stack start
```

Open:

- Symphony dashboard: <http://localhost:4001>
- Plane: <http://localhost>
- Gitea repository: <http://localhost:3000/forgeflow/demo-app>

## Run A Demo Task

Create a work item through the Plane API:

```sh
scripts/local-full-stack create-task
```

Or create one manually in Plane. New `Backlog` work items and `Todo` work items are picked up by Symphony.

Expected flow:

1. Symphony polls Plane for `Todo` work items.
2. Symphony selects an SSH worker.
3. The worker clones the Gitea repository.
4. Codex makes a repository change.
5. The after-run hook commits the change, pushes a branch, and creates a Gitea pull request.
6. The after-run hook comments on the Plane work item and moves it to `Done`.

## Experience Script

Use this sequence for a full local demo:

```sh
scripts/local-full-stack up
scripts/local-full-stack bootstrap-plane
scripts/local-full-stack start
scripts/local-full-stack create-task \
  "Create a ForgeFlow smoke file" \
  "Create src/generated/forgeflow-smoke.txt and add a Markdown result file under forgeflow-results/."
```

Then inspect:

- Symphony dashboard: <http://localhost:4001>
- Plane work item status and comments: <http://localhost>
- Gitea pull requests: <http://localhost:3000/forgeflow/demo-app/pulls>

## Stop Or Reset

```sh
scripts/local-full-stack down
```

To delete local volumes and start over:

```sh
scripts/local-full-stack reset
```

## Notes

The Codex worker uses `danger-full-access` in this local Docker setup because Docker Desktop does not
provide the user namespace support needed by Codex's normal Linux sandbox in this worker container.
Keep this scoped to local MVP testing. Production workers should use stronger isolation and return
Codex to `workspace-write` once the runtime supports the sandbox.
