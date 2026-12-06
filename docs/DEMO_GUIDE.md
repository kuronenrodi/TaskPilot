# TaskPilot 2.1.1 — Five-minute demo guide

**Live application:** https://kuronenrodi.github.io/TaskPilot/

## Demo scenario
A Finnish company is considering expansion into Germany. Management needs a recommendation covering market attractiveness, competitors, entry modes, risks and financial considerations.

## Before the demo
- Open the live application in a desktop browser.
- Have a phone ready if you want to show responsive use.
- Keep a sample workflow objective ready to paste.
- Optional: keep an external AI assistant open only if demonstrating manual prompt handoff.
- Do not rely on an internet connection for the core standalone app if you have the local HTML backup available.

## Five-minute sequence

| Time | Demonstration | What to explain |
|---|---|---|
| 0:00–0:40 | Create a workflow using the Germany expansion objective. | TaskPilot turns a broad objective into a structured plan. |
| 0:40–1:25 | Show the generated stages on the canvas. | The generator creates a 4–7 stage starting plan using local rules-based logic. |
| 1:25–2:05 | Select a stage and inspect its instructions. | Each stage has a purpose, actions, prompt guidance and expected output. |
| 2:05–2:45 | Change a specialist profile and copy a prompt. | Profiles provide role-specific prompt templates. External AI use is manual. |
| 2:45–3:35 | Edit a stage, update checklist/status and add notes or output. | The user stays in control and tracks reviewed work in one place. |
| 3:35–4:20 | Refresh the page and show the workflow remains. | The app saves data in this browser's local storage. |
| 4:20–5:00 | Export a JSON file and show the Import workflow control; optionally show the phone. | JSON import/export supports manual backup and transfer; there is no cloud sync. |

## Suggested opening
"TaskPilot is an offline-capable workflow planner. It helps users break a complex objective into stages, work through them with structured prompts and track progress. The goal is not to replace human judgement, but to organise how people use AI for multi-step work."

## Important terminology
Use **rules-based local generation**, **specialist prompt profiles** and **manual AI handoff**. Do not describe the product as autonomous AI agents, live AI generation, direct Claude control or cloud-synchronised software.

## If something fails during the demo
Use the standalone `index.html` backup, refresh the app, and use a previously exported JSON file if you need to restore a prepared workflow.
