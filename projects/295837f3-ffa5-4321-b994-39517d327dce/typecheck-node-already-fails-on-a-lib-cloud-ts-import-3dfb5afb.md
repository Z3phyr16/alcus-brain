---
id: 3dfb5afb-4cdb-4ad2-bace-2e0fa998a383
title: "typecheck:node already fails on a lib/cloud.ts import"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:0d42659a-2dcc-4da0-98fc-80a15270e552/tab-access"
createdAt: 2026-12-14T11:05:17.745Z
updatedAt: 2026-12-14T11:05:17.745Z
---
tests/unit/cloud-ui-helpers.test.ts imports src/renderer/src/lib/cloud.ts, which tsconfig.node.json does not include, so typecheck:node reports TS6307. It needs a tsconfig.node.json include entry.
