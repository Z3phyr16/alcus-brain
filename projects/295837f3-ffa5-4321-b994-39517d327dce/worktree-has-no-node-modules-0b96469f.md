---
id: 0b96469f-f382-46ad-a807-168caa51bacc
title: "Worktree has no node_modules"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:db205e23-d080-4406-90f1-bea71f652544/diagram-model"
createdAt: 2026-12-13T17:27:25.783Z
updatedAt: 2026-12-13T17:27:25.783Z
---
Fresh alcus worktrees lack node_modules; a junction to the main checkout's node_modules (New-Item -ItemType Junction) lets tsc, eslint and vitest run.
