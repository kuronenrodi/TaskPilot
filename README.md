# TaskPilot 2.1.1 — Offline-capable workflow planner

**Live application:** https://kuronenrodi.github.io/TaskPilot/

TaskPilot helps students and knowledge workers turn a complex objective into an editable, ordered workflow. It combines local rules-based plan generation, specialist prompt profiles, a visual canvas, progress tracking and a manual handoff to an external AI assistant.

## What it does
- Creates a starting plan of 4–7 ordered stages from an objective and optional context.
- Provides Project Manager, Research Analyst and Business Analyst prompt profiles.
- Lets users edit stage instructions, checklists, notes, expected outputs and status.
- Displays stages on a freeform canvas; moving a stage changes its visual position, not execution order.
- Supports copying prompts for manual use with an external AI assistant and saving reviewed results.
- Saves workflows in the current browser and supports JSON export and import for manual backup and transfer.
- Runs as a standalone HTML application without Node.js, npm, API keys or paid API calls.

## Important capability boundaries
The built-in generator uses local rules-based logic. The specialist profiles are prompt templates, not autonomous agents. External AI use is manual: the user copies a prompt, submits it to the external service, reviews the response and brings useful results back into TaskPilot.

There are no user accounts, cloud database, automatic cross-device synchronisation, autonomous AI execution or direct Claude control. Browser local storage is specific to the browser/device. Use JSON export and import to transfer a workflow manually.

## Getting started
1. Open the [live TaskPilot application](https://kuronenrodi.github.io/TaskPilot/).
2. Create a workflow and enter a clear objective.
3. Review and edit the generated stages.
4. Select a stage to inspect its prompt, checklist and notes.
5. Copy a prompt if you want to use an external AI assistant; review its response before saving useful output.
6. Use **Export workflow** to download a JSON backup. Use **Import workflow** to restore or transfer a JSON file.

The application is also available as `index.html` in this repository and can be opened locally in a modern browser.

## Documentation
- [Product requirements](PRD.md)
- [Build checklist](TASKS.md)
- [Five-minute demo guide](docs/DEMO_GUIDE.md)
- [Manual test record](docs/TEST_RESULTS.md)
- [Architecture and design decisions](docs/DECISIONS_AND_EVIDENCE.md)
- [Workflow diagram](docs/diagram.md)

## Release
Current release: **2.1.1**. The repository's `index.html` is the deployed standalone application.
