---
id: dd226078-a38a-4ec0-b9c4-9f614389f5a4
title: "No-input IPC channels use z.void()"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:40faf63b-2d5c-4ab2-88d3-0d4da0a31920/activity-backend"
createdAt: 2026-12-07T10:21:38.469Z
updatedAt: 2026-12-07T10:21:38.469Z
---
In src/shared/ipc.ts channels without input declare `input: z.void()`; handlers take no args. New channels must also be added to channels.ts.
