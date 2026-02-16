**Health First IT**

## Documentation Approach

We use a **hybrid documentation strategy** — technical docs live with the code they describe, while org-wide content lives in a central repository.

### How It Works

| Content Type | Where It Lives | Examples |
|-------------|---------------|----------|
| **Project docs** | In the project repo `/docs` | Architecture, deployment guides, API specs |
| **Org-wide docs** | Central `hf-it-docs` repo | Policies, runbooks, onboarding, standards |
| **Discovery** | This page + central index | Links to project docs across repos |

### Why GitHub for Docs

- **Version control** — full history, know who changed what and when
- **Review workflow** — PRs for doc changes, approvals before merge
- **Diagrams** — Mermaid renders natively in markdown
- **Single tool** — already in our stack, no additional licensing
- **Portable** — markdown goes anywhere, no vendor lock-in

## Repositories

### Active Projects

| Repo | Description |
|------|-------------|
| [agent-hr](https://github.com/HealthFirstIT/agent-hr) | AI virtual employee lifecycle management — recruitment, onboarding, governance |
| [openclaw-deploy](https://github.com/HealthFirstIT/openclaw-deploy) | Enterprise deployment templates for OpenClaw (Azure Container Apps, Bicep IaC) |

### Infrastructure & Operations

*Coming soon — runbooks, incident response, architecture decision records*

## Contributing

All documentation uses **Markdown** with optional **Mermaid** diagrams. Changes go through pull requests with at least one reviewer. See individual repo `CONTRIBUTING.md` files for project-specific guidelines.

---

*Health First Information Technology*
