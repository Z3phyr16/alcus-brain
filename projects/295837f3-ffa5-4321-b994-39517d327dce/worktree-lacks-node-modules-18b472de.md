---
id: 18b472de-a1fb-4673-a284-5d3c87065d37
title: "Worktree lacks node_modules"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:40faf63b-2d5c-4ab2-88d3-0d4da0a31920/dialog-overflow"
createdAt: 2026-12-07T10:20:52.550Z
updatedAt: 2026-12-21T08:31:33.334Z
---
Alcus worktrees have no node_modules, so eslint, tsc and vitest fail until dependencies are installed.

---
_2026-12-08_

The alcus worktrees have no node_modules, so npm run typecheck:web and eslint fail with 'tsc is not recognized'. Install dependencies or run checks from a checkout that has them.

---
_2026-12-21_

Fresh ALCUS worktrees have no node_modules, so typecheck, lint and vitest cannot run until dependencies are installed there.
