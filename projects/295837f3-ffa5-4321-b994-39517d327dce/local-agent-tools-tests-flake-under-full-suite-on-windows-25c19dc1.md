---
id: 25c19dc1-5acd-44e7-96dc-1fc334557d81
title: "local-agent-tools tests flake under full suite on Windows"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:db205e23-d080-4406-90f1-bea71f652544/integration-qa"
createdAt: 2026-12-13T18:20:14.439Z
updatedAt: 2026-12-13T18:20:14.439Z
---
tests/unit/local-agent-tools.test.ts 'full access still runs such syntax' can time out (5s) and fail afterEach with EPERM on the temp dir during npm test; it passes alone. Run it alone before treating it as a regression.
