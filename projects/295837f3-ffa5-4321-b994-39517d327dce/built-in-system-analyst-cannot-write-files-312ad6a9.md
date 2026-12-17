---
id: 312ad6a9-abc6-4120-9896-b13ec16dfd07
title: "Built-in System Analyst cannot write files"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:8c960cc1-2452-40f1-9834-aefbf824fa16/diagram-agent-panel"
createdAt: 2026-12-17T13:18:18.537Z
updatedAt: 2026-12-17T13:18:18.537Z
---
The system-analyst role defaults to permissionMode 'plan' with Write/Edit/NotebookEdit disallowed, so an analyst created from the role cannot write design/diagrams/*.mmd until its mode and disallowed tools are changed. The Diagrams panel warns about this.
