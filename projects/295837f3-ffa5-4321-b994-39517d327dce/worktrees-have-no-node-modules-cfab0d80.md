---
id: cfab0d80-2510-4a6f-ba33-b2a6a6c8bbca
title: "Worktrees have no node_modules"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:40faf63b-2d5c-4ab2-88d3-0d4da0a31920/activity-backend"
createdAt: 2026-12-07T10:21:38.468Z
updatedAt: 2026-12-07T10:21:38.468Z
---
Fresh ALCUS worktrees lack node_modules, so vitest/tsc fail with 'Cannot find package vitest'. A directory junction to the main checkout's node_modules makes them work; remember to remove it afterwards.
