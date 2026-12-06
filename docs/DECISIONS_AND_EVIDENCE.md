# TaskPilot — Decisions and evidence

| Topic | Decision | Rationale |
|---|---|---|
| Product scope | Offline-capable AI-assisted workflow planner | Reliable core workflow without a paid API |
| Architecture | Vanilla HTML/CSS/JavaScript standalone application | Simple deployment and no build/runtime installation for users |
| Generator | Local rules-based templates | No external API, credentials or per-use cost |
| Specialist roles | Project Manager, Research Analyst, Business Analyst | Clear task-specific prompt framing |
| External AI | Manual prompt handoff | User controls submission, review and reuse of output |
| Canvas | Freeform visual layout with sequential execution order | Visual flexibility without changing the plan's sequence |
| Persistence | Browser local storage with JSON import/export | Simple local persistence and portable manual backups |
| Delivery | GitHub repository and GitHub Pages | Public access for classroom demonstration |

## Evidence available
- Deployed application: https://kuronenrodi.github.io/TaskPilot/
- Repository source: `index.html`.
- User-reported manual acceptance: workflow creation, stage generation/editing/status, refresh persistence, JSON export/import and phone use.
- See `TEST_RESULTS.md` for the acceptance record and remaining screenshot evidence.

## Claims to avoid
Do not claim live AI generation, autonomous agents, direct Claude control, MCP execution, cloud sync, user accounts or multi-user collaboration. These are outside the current prototype scope.
