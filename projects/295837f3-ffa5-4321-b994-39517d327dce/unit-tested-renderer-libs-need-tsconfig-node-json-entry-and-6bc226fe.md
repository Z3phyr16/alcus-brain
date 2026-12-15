---
id: 6bc226fe-44ea-4b17-8a83-5434a5c460be
title: "Unit-tested renderer libs need tsconfig.node.json entry and relative imports"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:d1cbba18-3387-495e-a0f8-8345881275f7/skip-ai-setup"
createdAt: 2026-12-15T12:14:23.162Z
updatedAt: 2026-12-15T12:14:23.162Z
---
Vitest has no '@' alias and tsconfig.node.json lists renderer lib files explicitly. A new src/renderer/src/lib/*.ts under test must use relative imports and be added to tsconfig.node.json include, or typecheck:node fails with TS6307.
