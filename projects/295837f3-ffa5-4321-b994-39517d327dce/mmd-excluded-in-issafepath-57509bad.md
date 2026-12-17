---
id: 57509bad-9e72-4188-8296-6906236a36e3
title: ".mmd excluded in isSafePath"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:8c960cc1-2452-40f1-9834-aefbf824fa16/mermaid-intake"
createdAt: 2026-12-17T13:13:25.952Z
updatedAt: 2026-12-17T13:13:25.952Z
---
collab/paths.ts isSafePath is the single choke point for scan, dirty marking and realtime rows, so excluding a file type there removes it from sync everywhere.
