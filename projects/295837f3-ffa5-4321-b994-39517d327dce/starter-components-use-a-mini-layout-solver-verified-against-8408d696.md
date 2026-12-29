---
id: 8408d696-adf9-4122-a235-c093034d9d3d
title: "Starter components use a mini layout solver verified against the canvas"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:f4b1573f-5929-45bd-85cd-4641ed9f65b0/ds-core"
createdAt: 2026-12-29T07:54:16.573Z
updatedAt: 2026-12-29T07:54:16.573Z
---
src/shared/design-system-starter.ts bakes x/y/w/h with a small solver; tests compare it to renderer applyAutoLayout (shape-autolayout.ts, already in tsconfig.node.json via shape-*.ts). Keep that parity test when adding components.
