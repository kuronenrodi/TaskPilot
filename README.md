# TaskPilot 2.1.0 — Offline AI-assisted workflow planner

TaskPilot turns a complex objective into an editable, ordered workflow. It includes a local rules-based workflow generator, three specialist prompt profiles, a visual canvas, stage checklists, notes, manual external-AI handoff, local persistence and JSON backups.

## Run the application

The complete browser-ready edition is provided in [`TaskPilot_Application_Source.zip`](TaskPilot_Application_Source.zip). Extract it and open `index.html` in Chrome or Edge, or use Node.js 20+ and run `npm start`.

The repository also includes the product requirements, demo guide, test record and workflow diagram. The full packaged submission, including the visual PNG diagram and previews, is available separately as TaskPilot 2.1.0.

## Important capability boundaries

- Workflow generation is rules-based and runs locally; it is not live LLM generation.
- Project Manager, Research Analyst and Business Analyst are prompt profiles, not autonomous agents.
- Claude use is manual: copy the prepared prompt, submit it yourself, review the response and paste the useful output back into TaskPilot.
- No paid API, API key, account, cloud database or internet connection is required for core features.
- Workflow data is stored in this browser's local storage. Export JSON backups regularly.

## Validation

Run `npm run check` and `npm test` from the extracted source directory. See [`docs/TEST_RESULTS.md`](docs/TEST_RESULTS.md) for what has and has not been verified.