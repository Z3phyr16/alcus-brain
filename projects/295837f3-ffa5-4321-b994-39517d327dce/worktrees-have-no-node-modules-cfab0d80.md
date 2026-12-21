---
id: cfab0d80-2510-4a6f-ba33-b2a6a6c8bbca
title: "Worktrees have no node_modules"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:40faf63b-2d5c-4ab2-88d3-0d4da0a31920/activity-backend"
createdAt: 2026-12-07T10:21:38.468Z
updatedAt: 2026-12-21T08:32:54.819Z
---
Fresh ALCUS worktrees lack node_modules, so vitest/tsc fail with 'Cannot find package vitest'. A directory junction to the main checkout's node_modules makes them work; remember to remove it afterwards.

---
_2026-12-08_

A fresh ALCUS worktree has no node_modules, so tsc, eslint and run-vitest-in-electron fail. A temporary junction (New-Item -ItemType Junction -Path node_modules -Target <main checkout>\node_modules) fixes it; remove it afterwards.

---
_2026-12-08_

A fresh ALCUS worktree has no node_modules; a Windows junction to the main repo's node_modules (cmd //c mklink //J) lets tsc/vitest/electron-vite run. Remove it with cmd //c rmdir node_modules (removes only the link).

---
_2026-12-13_

A fresh ALCUS worktree lacks node_modules, so npm run typecheck fails with 'tsc is not recognized'. A junction to the main checkout's node_modules (New-Item -ItemType Junction) fixes it and is git-ignored.

---
_2026-12-15_

A fresh worktree can't run tsc, eslint or vitest. Create a junction to the main checkout's node_modules with `cmd //c mklink //J node_modules <main>\node_modules`; it is gitignored.

---
_2026-12-15_

Fresh ALCUS worktrees lack node_modules; tsc/eslint fail until you junction the main checkout's node_modules in (and delete the junction with (Get-Item node_modules).Delete(), not rmdir).

---
_2026-12-15_

Fresh ALCUS worktrees lack node_modules, so npm run typecheck/eslint fail. Junction the main checkout's node_modules (cmd //c mklink //J node_modules <main>\node_modules), run checks, then remove it with cmd //c rmdir node_modules (removes only the link). Remove any stray node_modules/.cache that eslint created first.

---
_2026-12-21_

Worktrees under AppData/alcus/worktrees lack node_modules; junction the main checkout's node_modules temporarily to run vitest/tsc/eslint, then remove the junction.
