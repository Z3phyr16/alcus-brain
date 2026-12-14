---
id: 9e997846-1c3f-464e-bd6d-c83ebe301c1a
title: "Read-only in the Diagrams editor lives in the zustand store"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:0d42659a-2dcc-4da0-98fc-80a15270e552/editor-readonly"
createdAt: 2026-12-14T09:15:43.275Z
updatedAt: 2026-12-14T09:15:43.275Z
---
useDiagramStore.readOnly (set via setReadOnly in a useLayoutEffect in DiagramsTab) makes edit/preview/undo/page actions no-ops and clamps tool to select/hand. Autosave and file actions in use-diagram-session read the same flag. load()/clear() must preserve it.
