# TaskPilot workflow diagram

```mermaid
flowchart TD
  A[User objective and context] --> B[Local rules-based generator]
  B --> C[Ordered workflow stages]
  C --> D[Select specialist prompt profile]
  D --> E[Review and copy stage prompt]
  E --> F[Optional manual handoff to Claude]
  F --> G[User reviews external response]
  G --> H[Save output, notes and checklist]
  H --> I[Update stage status and progress]
  I --> J[Next unfinished stage]
  J -->|repeat| D
  I --> K[Export JSON backup]
  H --> L[Browser localStorage]
```

Dragging a stage changes its visual coordinates only. The workflow's stored stage order remains unchanged.