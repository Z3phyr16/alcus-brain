---
id: 061f5e0b-ad09-48b8-ba0b-9bcaa4435da5
title: "noUncheckedIndexedAccess applies to tests too"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:db205e23-d080-4406-90f1-bea71f652544/diagram-model"
createdAt: 2026-12-13T17:27:25.786Z
updatedAt: 2026-12-13T17:27:25.786Z
---
tsconfig.node.json typechecks tests/unit, so array indexing in tests needs ! or guards; bulk-fix with a regex adding ! after [i]/[0].
