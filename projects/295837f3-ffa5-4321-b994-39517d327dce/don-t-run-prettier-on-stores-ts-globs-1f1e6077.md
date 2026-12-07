---
id: 1f1e6077-9004-4f8f-a977-f4e0650a94e3
title: "Don't run prettier on stores/*.ts globs"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:40faf63b-2d5c-4ab2-88d3-0d4da0a31920/activity-ui"
createdAt: 2026-12-07T10:24:32.000Z
updatedAt: 2026-12-07T10:24:32.000Z
---
Prettier --write on src/renderer/src/stores/*.ts reformatted the unrelated layout.ts; format only the files you changed.
