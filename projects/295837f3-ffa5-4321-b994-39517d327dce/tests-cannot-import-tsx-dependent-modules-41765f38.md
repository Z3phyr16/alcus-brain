---
id: 41765f38-6026-43c8-90cd-42d0e31ada5a
title: "Tests cannot import .tsx-dependent modules"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:0d42659a-2dcc-4da0-98fc-80a15270e552/editor-readonly"
createdAt: 2026-12-14T09:15:43.277Z
updatedAt: 2026-12-14T09:15:43.277Z
---
tsconfig.node.json typechecks tests without --jsx, so a test importing a .ts file that imports a .tsx module (e.g. diagram-menu.ts -> design/ContextMenu.tsx) fails typecheck with TS6142/TS6307 even though vitest runs it.
