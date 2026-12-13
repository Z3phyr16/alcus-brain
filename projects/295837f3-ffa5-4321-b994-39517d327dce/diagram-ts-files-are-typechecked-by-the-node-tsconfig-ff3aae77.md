---
id: ff3aae77-81d7-4c6f-b0cf-66b3c0f57671
title: "diagram-*.ts files are typechecked by the node tsconfig"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:db205e23-d080-4406-90f1-bea71f652544/diagram-tools"
createdAt: 2026-12-13T18:15:11.499Z
updatedAt: 2026-12-13T18:15:11.499Z
---
tsconfig.node.json includes src/renderer/src/components/diagrams/diagram-*.ts, so any file with that prefix must be DOM-free and must not import .tsx components. Name DOM/React-dependent helpers differently (e.g. export-actions.ts, svg-export.ts).
