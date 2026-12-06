# TaskPilot test results

**Release:** 2.1.1  
**Validation date:** 6 December 2026

## Manual user acceptance — passed as reported
The user tested the deployed application and confirmed the following:

- [x] Create a workflow.
- [x] Generate workflow stages.
- [x] Edit a stage and its instructions.
- [x] Change a stage's status.
- [x] Refresh and confirm the workflow remains saved.
- [x] Export a workflow as JSON.
- [x] Import the exported JSON workflow.
- [x] Open and use the application on a phone.

These are user-reported manual checks. They are not represented as automated test results or as a formal cross-browser/device test matrix.

## Validation scope
The successful phone check confirms the user was able to use the app on their phone. Additional testing on other devices, browsers and screen sizes may still be useful, but is not required to describe the reported result accurately.

## Known limitations
- Workflows are stored in the current browser's local storage.
- Data is not automatically synchronised between devices.
- JSON export/import is required for manual transfer and backup.
- The built-in generator is rules-based, not live LLM generation.
- Specialist profiles are prompt templates, not autonomous agents.
- External AI handoff is manual and user-controlled.

## Evidence still to capture
- [ ] Screenshot of the dashboard and create-workflow view.
- [ ] Screenshot of a generated workflow on the canvas.
- [ ] Screenshot of a selected stage in the inspector.
- [ ] Screenshot of import/export controls.
- [ ] Screenshot of the app at a phone-sized viewport.
