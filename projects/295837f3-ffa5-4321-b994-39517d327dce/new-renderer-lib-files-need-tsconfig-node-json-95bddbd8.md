---
id: 95bddbd8-b768-4df5-9592-7b3855f2bd72
title: "New renderer lib files need tsconfig.node.json"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:8c960cc1-2452-40f1-9834-aefbf824fa16/diagram-agent-panel"
createdAt: 2026-12-17T13:18:18.516Z
updatedAt: 2026-12-17T13:18:18.516Z
---
Unit tests import renderer lib files by relative path, and tsconfig.node.json lists each file explicitly (it has no '@/' alias), so a new src/renderer/src/lib/*.ts file used by a test must be added to its include list.
