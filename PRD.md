# TaskPilot — Product Requirements Document

**Version:** 2.1.0  
**Course:** AI in Expert Work — Vibe Coding  
**Status:** Prototype scope

## Product summary
TaskPilot is an offline-capable AI-assisted workflow planner. It transforms a user's objective into an ordered set of stages. Each stage contains a purpose, recommended actions, a specialist prompt, expected output and completion criteria. Users manage progress on a visual canvas, hand prompts to an external AI assistant and save reviewed results.

The built-in workflow generator is rules-based. Specialist profiles are role-specific prompt templates, not autonomous agents. No paid API is required.

## Problem and target user
Students and knowledge workers use AI assistants for multi-step work but struggle with sequencing, prompt context and progress tracking. TaskPilot structures that work into editable stages with reusable specialist prompts and completion criteria.

## Goals
1. Generate a 4–7 stage starting plan locally from an objective and optional context.
2. Provide Project Manager, Research Analyst and Business Analyst prompt profiles.
3. Support workflow-level and per-stage profile assignment.
4. Allow stage editing, status tracking, checklists, notes and saved outputs.
5. Store workflows in browser local storage and support JSON import/export.
6. Provide a visual canvas where dragging changes layout only, not execution order.
7. Provide a standalone browser build without Node.js.

## Non-goals
Paid or metered LLM APIs, autonomous agent execution, automatic Claude control, MCP servers, cloud databases, authentication, collaboration, live web research, document ingestion and native mobile apps.

## Functional requirements
| ID | Requirement | Acceptance evidence |
|---|---|---|
| F-01 | Create workflow | Valid objective creates a workflow; blank objective is rejected. |
| F-02 | Local plan generation | Creates 4–7 ordered stages without an API call. |
| F-03 | Stage prompts | Every stage has editable, copyable instructions and output guidance. |
| F-04 | Specialist profiles | Three profiles can be assigned at workflow or stage level. |
| F-05 | Stage lifecycle | Stages can be started, completed and reopened. |
| F-06 | Checklist | Completion criteria can be independently checked. |
| F-07 | Notes and result | User can save notes and external-AI output. |
| F-08 | Persistence | Refresh retains the workflow in the same browser. |
| F-09 | Canvas | Dragging changes visual coordinates only. |
| F-10 | Workflow management | Duplicate, delete, import and export are supported. |
| F-11 | Manual handoff | User copies prompt, submits externally and pastes reviewed output. |
| F-12 | Standalone app | Runs without Node.js, npm, API key or external scripts/stylesheets. |

## Data and privacy
Workflow data remains in browser local storage on the current device. There is no account or remote database. Users must export backups. Do not send confidential data to external AI providers without authorisation.

## Success criteria
A user can create, inspect, edit, progress, save, export and restore a workflow; perform a manual AI handoff; and explain product limitations accurately. The core workflow must function without paid APIs or internet access.