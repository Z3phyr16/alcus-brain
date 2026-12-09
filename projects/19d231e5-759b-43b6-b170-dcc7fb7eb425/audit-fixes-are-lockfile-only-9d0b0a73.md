---
id: 9d0b0a73-43ac-4231-8e55-2f61a38f7468
title: "Audit fixes are lockfile-only"
tags: []
scope: project
projectId: 19d231e5-759b-43b6-b170-dcc7fb7eb425
source: "plan:19e92695-44b0-42ce-92d1-19eb158ae406/auth-audit"
createdAt: 2026-12-09T16:26:55.566Z
updatedAt: 2026-12-09T16:26:55.566Z
---
Most npm audit fixes only change package-lock.json, so scopes limited to package.json cannot apply them; the server effect/prisma advisory needs a breaking --force downgrade.
