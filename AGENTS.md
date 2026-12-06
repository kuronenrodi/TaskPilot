# TaskPilot contributor instructions

- No paid API, API keys or external AI service calls.
- Label the built-in generator as rules-based local logic, not live LLM generation.
- Specialist profiles are prompt templates, not autonomous agents.
- Claude handoff is manual and user-controlled.
- Preserve the vanilla HTML/CSS/JavaScript architecture and localStorage key `taskpilot.workflows.v1`.
- Canvas dragging may update only visual coordinates; stage order controls execution sequence.
- Escape user-provided strings before inserting them into HTML.
- Do not add analytics, tracking, credentials or remote dependencies.
- Run `npm run check` and `npm test` after code changes.
- Do not claim browser interaction tests passed unless performed in a real browser.