---
id: ece25d79-1da8-4943-80fc-4b3a340afebd
title: "Contract test for hand-run SQL"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:0d42659a-2dcc-4da0-98fc-80a15270e552/cloud-qa"
createdAt: 2026-12-14T11:09:35.969Z
updatedAt: 2026-12-14T11:09:35.969Z
---
tests/unit/cloud-sql-contract.test.ts parses supabase/migrations/0002 and the cloud service source so RPC names, p_* params, roles, tab keys and read-only grants cannot drift unnoticed.
