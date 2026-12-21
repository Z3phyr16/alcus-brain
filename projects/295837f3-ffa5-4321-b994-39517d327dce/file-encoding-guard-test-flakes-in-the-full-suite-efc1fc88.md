---
id: efc1fc88-f019-48ab-8ec7-40876ea50593
title: "file-encoding-guard test flakes in the full suite"
tags: ["tests", "flaky"]
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:cf5c695c-8e3b-4fd5-9c08-f19d28bef9e1"
createdAt: 2026-12-21T08:49:59.585Z
updatedAt: 2026-12-21T08:49:59.585Z
---
tests/unit/file-encoding-guard.test.ts 'leaves non-UTF-8 files byte for byte' can fail during a full vitest run (worker under load, ~10s) and pass when run alone. Re-run the file alone before treating it as a regression.
