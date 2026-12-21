---
id: fb2f1aba-75da-46fe-9cd5-8ace7cf5442d
title: "New resizable panels need layout store registration"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:cf5c695c-8e3b-4fd5-9c08-f19d28bef9e1/inspector-room"
createdAt: 2026-12-21T08:31:33.336Z
updatedAt: 2026-12-21T08:31:33.336Z
---
ResizeHandle reads min/max and persistence from PANELS in src/renderer/src/stores/layout.ts; add the id there, in defaults() and in load() before using it.
