---
id: ed7ff74e-4e3f-40ac-94b4-eee5f21d9fa7
title: "Raw error.message in controllers leaks Prisma text"
tags: []
scope: project
projectId: 19d231e5-759b-43b6-b170-dcc7fb7eb425
source: "plan:19e92695-44b0-42ce-92d1-19eb158ae406/auth-audit"
createdAt: 2026-12-09T16:26:55.563Z
updatedAt: 2026-12-09T16:26:55.563Z
---
Use sendServiceError (shared/helpers/controllerErrors.ts) in catch blocks instead of sendError(res, error.message); it maps Prisma errors to generic sentences and 500s.
