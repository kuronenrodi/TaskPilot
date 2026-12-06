# TaskPilot test results

**Release:** 2.1.0  
**Validation date:** 6 December 2026

## Automated checks — passed
- `node --check src/app.js`
- `node --check server/index.mjs`
- `npm run check`
- `npm test` — 8 tests passed, 0 failed.
- Standalone/source parity and no-external-script checks passed.

## Local server smoke test — passed
The local static server served the app, JavaScript and diagram. The old `/api/status` AI endpoint returned HTTP 404.

## Manual browser acceptance — pending
The following checks must be completed in Chrome or Edge on the actual demo machine:
- [ ] Open standalone HTML.
- [ ] Create a market-entry workflow and confirm 4–7 stages.
- [ ] Select stages and confirm inspector details update.
- [ ] Change workflow and stage specialist profiles.
- [ ] Edit and copy a prompt.
- [ ] Add a note and save sample external-AI output.
- [ ] Check/uncheck completion criteria.
- [ ] Start, complete and reopen a stage.
- [ ] Drag a node and verify execution order is unchanged.
- [ ] Refresh and verify persistence.
- [ ] Duplicate, delete, export and import a workflow.
- [ ] Check a narrow/mobile viewport.

Do not mark an item complete until manually verified. Static tests do not prove browser interactions on every device.