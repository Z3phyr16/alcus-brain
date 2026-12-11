---
id: d2b7857b-d1ab-410c-a679-a21769f118b8
title: "Alcus worktrees lack node_modules"
tags: []
scope: project
projectId: 19d231e5-759b-43b6-b170-dcc7fb7eb425
source: "plan:66923f43-3581-49ff-aa81-e674dbeba30a/sound"
createdAt: 2026-12-11T14:44:12.702Z
updatedAt: 2026-12-11T14:44:12.702Z
---
cmis-front in an Alcus worktree has no node_modules, so npx tsc prints a 'not the tsc command' error and eslint can't find @eslint/js. Run npm ci in cmis-front first (about 1 minute).
