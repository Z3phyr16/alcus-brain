---
id: 21a7c5ae-20e9-4e3d-88fd-14da596b9b24
title: "Don't leave node_modules junctions in ALCUS worktrees"
tags: ["worktree", "windows"]
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:b7d15623-c87b-4f66-bd05-d4278cf8ad8a"
createdAt: 2026-12-08T16:30:11.781Z
updatedAt: 2026-12-08T16:30:11.781Z
---
When linking the main checkout's node_modules into a worktree to run checks, remove the junction with `cmd /c rmdir <path>` (it removes only the link) before ALCUS cleans up the worktree. A recursive delete could follow the junction into the real node_modules.
