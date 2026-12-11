---
id: 7156a3af-b186-4247-a6c6-f5070b471ea4
title: "Worktree needs npm ci"
tags: []
scope: project
projectId: 19d231e5-759b-43b6-b170-dcc7fb7eb425
source: "plan:66923f43-3581-49ff-aa81-e674dbeba30a/bmi-preg"
createdAt: 2026-12-11T14:43:23.434Z
updatedAt: 2026-12-11T14:43:23.434Z
---
Fresh alcus worktrees have no node_modules in cmis-front; run npm ci there before npx tsc -b / eslint (npx tsc otherwise prints a bogus 'not the tsc command' message).
