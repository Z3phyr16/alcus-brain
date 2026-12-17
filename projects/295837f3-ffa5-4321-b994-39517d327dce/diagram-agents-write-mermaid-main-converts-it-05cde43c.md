---
id: 05cde43c-9000-48b8-867e-7212fa79eea1
title: "Diagram agents write Mermaid, main converts it"
tags: ["diagrams", "mermaid", "agents"]
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:8c960cc1-2452-40f1-9834-aefbf824fa16"
createdAt: 2026-12-17T13:23:13.804Z
updatedAt: 2026-12-17T13:23:13.804Z
---
The Diagrams agent chat (components/diagrams/DiagramAgentPanel.tsx, lib/diagram-agent.ts) has agents write design/diagrams/<slug>.mmd (flowchart or erDiagram; front matter title:/page:). diagrams.ts intakes it (watcher plus a scan at watch start) using mergeMermaidIntoDiagram (src/shared/diagram-mermaid-merge.ts). That keeps matching nodes' positions, deletes the .mmd and emits diagrams:changed; parse errors emit diagrams:mermaid-error. .mmd files are excluded from collab sync (collab/paths.ts). Plain project chats run in the main folder, which is why the watcher sees agent writes; Lead items use worktrees.
