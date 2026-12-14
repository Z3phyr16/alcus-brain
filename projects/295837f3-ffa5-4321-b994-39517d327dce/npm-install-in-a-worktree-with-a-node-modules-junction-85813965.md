---
id: 85813965-f8e1-4e05-a7e9-8d208b397668
title: "npm install in a worktree with a node_modules junction"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:065efee5-8982-4979-8ce1-4b1ee2d9a366/account-service"
createdAt: 2026-12-14T06:47:28.747Z
updatedAt: 2026-12-14T06:47:28.747Z
---
npm install tries to rebuild better-sqlite3 and fails without build tools; use `npm install <pkg> --ignore-scripts`. npm may replace the junction with a real node_modules dir.
