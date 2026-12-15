---
id: 0b96469f-f382-46ad-a807-168caa51bacc
title: "Worktree has no node_modules"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:db205e23-d080-4406-90f1-bea71f652544/diagram-model"
createdAt: 2026-12-13T17:27:25.783Z
updatedAt: 2026-12-15T13:44:01.212Z
---
Fresh alcus worktrees lack node_modules; a junction to the main checkout's node_modules (New-Item -ItemType Junction) lets tsc, eslint and vitest run.

---
_2026-12-15_

Fresh ALCUS worktrees have no node_modules, so tsc and eslint fail. Link the main checkout's folder with a junction (cmd /c mklink /J node_modules <main>\node_modules) and remove it with cmd /c rmdir node_modules when done. The test script is `npm test`; there is no test:unit.

---
_2026-12-15_

Junction the main checkout's node_modules in (cmd /c mklink /J) before typecheck, eslint or tests, and remove it with cmd /c rmdir afterwards.
