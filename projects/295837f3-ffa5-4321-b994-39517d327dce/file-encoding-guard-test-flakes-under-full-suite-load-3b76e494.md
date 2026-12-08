---
id: 3b76e494-0372-425d-b26d-9cfe31d1f57e
title: "file-encoding-guard test flakes under full suite load"
tags: ["tests", "flaky"]
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:ef94f735-e9f1-49c3-8db1-257f5bd57223"
createdAt: 2026-12-08T05:32:42.527Z
updatedAt: 2026-12-08T05:32:42.527Z
---
tests/unit/file-encoding-guard.test.ts 'leaves non-UTF-8 files byte for byte' can fail during the full unit run (worker timing) but passes when run alone, on main too. Run it on its own before treating it as a regression.
