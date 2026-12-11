---
id: 29d76159-0897-48cc-a22d-e70bdf787900
title: "Fresh worktree needs npm ci + npm run build before tests"
tags: []
scope: project
projectId: 19d231e5-759b-43b6-b170-dcc7fb7eb425
source: "plan:66923f43-3581-49ff-aa81-e674dbeba30a/be-optional"
createdAt: 2026-12-11T14:43:39.430Z
updatedAt: 2026-12-11T14:43:39.430Z
---
A new worktree has no node_modules or src/generated/prisma. Run npm ci then npm run build (prisma generate + tsc) in cmis-server; bare npx prisma pulls Prisma 8 and fails.
