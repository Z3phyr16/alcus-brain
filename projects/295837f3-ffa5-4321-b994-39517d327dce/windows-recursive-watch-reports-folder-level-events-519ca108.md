---
id: 519ca108-455e-4edb-8073-70ceba111583
title: "Windows recursive watch reports folder-level events"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:db205e23-d080-4406-90f1-bea71f652544/diagram-service"
createdAt: 2026-12-13T17:42:08.978Z
updatedAt: 2026-12-13T17:42:08.978Z
---
fs.watch recursive on design/ emits the name 'diagrams' whenever files in it change on Windows. Treat folder-level events as news only when the folder's existence changed, or every own save emits an empty-slug event.
