---
id: 01d2c7f1-71b6-4ef9-8360-421db4819a99
title: "Server effect/prisma advisory needs breaking fix"
tags: []
scope: project
projectId: 19d231e5-759b-43b6-b170-dcc7fb7eb425
source: "plan:19e92695-44b0-42ce-92d1-19eb158ae406/npm-audit-fix"
createdAt: 2026-12-09T16:29:45.179Z
updatedAt: 2026-12-09T16:29:45.179Z
---
npm audit fix leaves effect <=3.22.0 (high ReDoS) via @prisma/config and prisma; the only offered fix is --force, which installs prisma@6.12.0, a breaking downgrade. Needs a prisma upgrade once a patched effect ships.
