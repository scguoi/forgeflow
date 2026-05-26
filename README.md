# ForgeFlow

Open-source agent orchestration for turning Plane work items into Gitea pull requests.

ForgeFlow connects:

- Plane for project and work item management.
- Gitea for repositories, pull requests, reviews, and CI integration.
- Symphony for agent orchestration, workspace isolation, retries, and observability.

## Goal

The first milestone is a minimal enterprise workflow:

```text
Plane Todo -> Symphony run -> Gitea PR -> Plane Human Review
```

The long-term goal is a self-hostable engineering automation platform where teams define work in Plane, review code in Gitea, and let Symphony coordinate agent execution safely.

## Repository Role

This repository is the integration and product repository for ForgeFlow. It should contain:

- Architecture documentation.
- Deployment files.
- Example workflows.
- Local development bootstrap scripts.
- Compatibility notes for Plane, Gitea, and Symphony forks.
- ADRs for major product and technical decisions.

Core code changes should usually happen in the Symphony fork first:

<https://github.com/scguoi/symphony>

