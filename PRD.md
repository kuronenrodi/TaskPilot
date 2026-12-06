# TaskPilot — Product Requirements Document

**Version:** 2.1.1  
**Course:** AI in Expert Work — Vibe Coding  
**Status:** Working prototype / course submission

## Product summary
TaskPilot is an offline-capable workflow planner that turns a user's objective into an editable sequence of stages. Each stage contains a purpose, recommended actions, specialist prompt guidance, expected output and completion criteria. Users organise work on a visual canvas, track progress and save reviewed results from optional external-AI assistance.

The built-in workflow generator is rules-based local logic. Specialist profiles are role-specific prompt templates, not autonomous agents. No paid API is required.

## Problem and target user
Students and knowledge workers use AI assistants for multi-step work but can struggle to sequence tasks, maintain prompt context and track progress. TaskPilot provides a structured workspace for breaking an objective into manageable stages and keeping the work organised.

## Goals
1. Generate a 4–7 stage starting plan locally from an objective and optional context.
2. Provide Project Manager, Research Analyst and Business Analyst prompt profiles.
3. Support workflow-level and per-stage profile assignment.
4. Allow stage editing, status tracking, checklists, notes and saved outputs.
5. Store workflows in browser local storage and support JSON import/export.
6. Provide a visual canvas where dragging changes layout only, not execution order.
7. Provide a standalone browser build without Node.js or paid API access.

## Non-goals
Live LLM generation inside the application, autonomous agent execution, automatic Claude control, MCP integration, cloud database, authentication, collaboration, live web research, document ingestion and native mobile applications.

## Functional requirements
| ID | Requirement | Acceptance evidence |
|---|---|---|
| F-01 | Create workflow | User creates a workflow from an objective. |
| F-02 | Local plan generation | Generator creates 4–7 ordered stages without an API call. |
| F-03 | Stage prompts | Stage instructions can be inspected, edited and copied. |
| F-04 | Specialist profiles | Three specialist prompt profiles can be assigned. |
| F-05 | Stage lifecycle | User can update stage progress/status. |
| F-06 | Checklist | Completion criteria can be checked independently. |
| F-07 | Notes and result | User can save notes and reviewed external-AI output. |
| F-08 | Persistence | Refresh retains the workflow in the same browser. |
| F-09 | Canvas | Dragging changes visual coordinates only. |
| F-10 | Workflow management | User can duplicate, delete, import and export workflows. |
| F-11 | Manual handoff | User copies a prompt, submits it externally and reviews the response. |
| F-12 | Standalone app | App runs from a standalone HTML file without Node.js or API key. |
| F-13 | Responsive use | User has confirmed the app works on a phone. |

## Data and privacy
Workflow data is stored in browser local storage on the current device/browser. There is no account or remote database, and no automatic cross-device sync. JSON export/import is the manual transfer and backup mechanism. Users should not submit confidential information to external AI providers without authorisation.

## Success criteria
A user can create, inspect, edit, progress, save, export and restore a workflow; perform a manual AI handoff; use the application on desktop and phone; and explain its limitations accurately.
