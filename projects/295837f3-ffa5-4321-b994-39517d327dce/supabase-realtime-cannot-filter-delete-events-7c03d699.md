---
id: 7c03d699-23e5-412c-8280-5592cab15702
title: "Supabase realtime cannot filter DELETE events"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:0d42659a-2dcc-4da0-98fc-80a15270e552/cloud-qa"
createdAt: 2026-12-14T11:09:35.951Z
updatedAt: 2026-12-14T11:09:35.951Z
---
postgres_changes filters (e.g. user_id=eq.X) are not applied to DELETE events, so a filtered subscription misses removals. Subscribe unfiltered and refresh in the handler; RLS still gates inserts and updates.
