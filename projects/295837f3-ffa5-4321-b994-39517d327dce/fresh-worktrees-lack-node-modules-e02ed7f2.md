---
id: e02ed7f2-652c-4de4-a55e-2fc46dd7a726
title: "Fresh worktrees lack node_modules"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:8710441c-5dc8-46b0-95ee-bbef498e4204/secpg-tab"
createdAt: 2026-12-08T08:58:06.896Z
updatedAt: 2026-12-08T08:58:06.896Z
---
Checks fail with 'tsc is not recognized' in a new worktree. Junction the main checkout's node_modules (New-Item -ItemType Junction in PowerShell; cmd mklink via Git Bash fails) and remove it after.
