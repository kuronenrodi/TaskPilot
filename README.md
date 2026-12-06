# TaskPilot 2.1.0 — Offline AI-assisted workflow planner

TaskPilot turns a complex objective into an editable workflow. It includes local rules-based workflow generation, three specialist prompt profiles, a visual canvas, stage checklists, notes, manual external-AI handoff and local persistence.

## Project contents

This GitHub repository currently contains the planning and documentation deliverables: the product requirements, task checklist, build status, design decisions, demo guide and testing record. The runnable application/source package is supplied separately as `TaskPilot_2.1.0.zip` for course submission; it is not embedded in this repository.

## Capability boundaries

- Workflow generation is rules-based and runs locally; it is not live LLM generation.
- Project Manager, Research Analyst and Business Analyst are prompt profiles, not autonomous agents.
- Claude use is manual: copy the prepared prompt, submit it yourself, review the response and paste the useful output back into TaskPilot.
- No paid API, API key, account, cloud database or internet connection is required for core features.
- Workflow data is stored in this browser's local storage. Export JSON backups regularly.

## Documentation

- [`PRD.md`](PRD.md) — product requirements and scope
- [`TASKS.md`](TASKS.md) — implementation checklist
- [`docs/DEMO_GUIDE.md`](docs/DEMO_GUIDE.md) — five-minute demo sequence
- [`docs/TEST_RESULTS.md`](docs/TEST_RESULTS.md) — automated checks and pending manual browser acceptance
- [`docs/DECISIONS_AND_EVIDENCE.md`](docs/DECISIONS_AND_EVIDENCE.md) — architecture and scope decisions

## Validation status

Automated checks passed on the local project. Manual Chrome/Edge acceptance remains pending; see `docs/TEST_RESULTS.md`. Do not interpret automated checks as proof of browser interaction acceptance.