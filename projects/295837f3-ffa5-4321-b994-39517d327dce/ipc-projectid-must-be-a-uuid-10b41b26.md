---
id: 10b41b26-040b-47f8-929f-874e7b4d7e16
title: "IPC projectId must be a UUID"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:db205e23-d080-4406-90f1-bea71f652544/diagram-service"
createdAt: 2026-12-13T17:42:08.976Z
updatedAt: 2026-12-13T17:42:08.976Z
---
idSchema is z.uuid(), so contract tests that safeParse channel inputs need a real UUID projectId, while service-level tests can pass any string.
