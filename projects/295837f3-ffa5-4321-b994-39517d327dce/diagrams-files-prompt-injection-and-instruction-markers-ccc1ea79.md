---
id: ccc1ea79-b5af-4a79-b77b-4231e0bb09e9
title: "Diagrams: files, prompt injection and instruction markers"
tags: ["diagrams", "agents", "prompt"]
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:db205e23-d080-4406-90f1-bea71f652544"
createdAt: 2026-12-13T18:21:06.155Z
updatedAt: 2026-12-13T18:21:06.155Z
---
Diagrams are saved as design/diagrams/<slug>.json (model in src/shared/diagram-*.ts behind the src/shared/diagrams.ts barrel; service in src/main/services/diagrams.ts; editor in src/renderer/src/components/diagrams). Agent references are built by src/main/services/project-references.ts from the MAIN project folder and injected in prepareSharedPrompt (shared-context.ts) via tasks.ts, which passes projectRoot. They are re-sent only when conversation_session.references_hash changes. Instructions are nodes with role 'instruction' (sticky/text only) in diagrams, and text starting with 'Instruction:', 'TODO:' or 'Note for agents:' in design/files/main.json.
