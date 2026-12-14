---
id: 64ac151d-4d54-4a64-95e7-2bd1899d748f
title: "Read-only guard point in the Design editor"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:0d42659a-2dcc-4da0-98fc-80a15270e552/editor-readonly"
createdAt: 2026-12-14T09:15:43.259Z
updatedAt: 2026-12-14T09:15:43.259Z
---
All Design edits go through apply() in ShapeEditorBody. guardHistory(readOnly, prev, next) in shape-readonly.ts keeps prev when present.pages changed; setActivePage keeps the pages reference, so page switching still passes. Agent-sync writes use setHist directly and stay allowed.
