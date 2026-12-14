---
id: 4f7d14e2-1c8c-4b3f-85b2-e1bcfb9659c6
title: "Lint rules for refs and state in React 19 code"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:0d42659a-2dcc-4da0-98fc-80a15270e552/tab-access"
createdAt: 2026-12-14T11:05:17.718Z
updatedAt: 2026-12-14T11:05:17.718Z
---
This repo's eslint (react-hooks) rejects ref.current writes during render and setState inside an effect body. Update refs in a useEffect, and derive state during render with the 'adjust state while rendering' pattern instead of an effect that calls setState.
