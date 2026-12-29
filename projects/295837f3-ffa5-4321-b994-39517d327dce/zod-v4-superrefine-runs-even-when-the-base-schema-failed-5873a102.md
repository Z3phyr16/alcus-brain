---
id: 5873a102-7fa2-47d9-bc96-e66abfea8ba2
title: "zod v4 superRefine runs even when the base schema failed"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:f4b1573f-5929-45bd-85cd-4641ed9f65b0/ds-core"
createdAt: 2026-12-29T07:54:16.572Z
updatedAt: 2026-12-29T07:54:16.572Z
---
A superRefine on z.object({shapes: z.array().min(1)}) still executes with an empty array, so index access like shapes[0].parentId throws instead of reporting a validation issue. Guard with an early return.
