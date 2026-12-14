---
id: 6a516f4c-6fd5-43ad-9b2e-c9e307997cf9
title: "Guard uuid casts in policies with a helper"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:7620e702-8ed5-423e-9b85-b8119e2dccbc/collab-schema"
createdAt: 2026-12-14T12:01:29.527Z
updatedAt: 2026-12-14T12:01:29.527Z
---
Postgres does not guarantee AND short-circuit order, so a regex check next to a ::uuid cast in a policy can still raise. Use a plpgsql safe_uuid() (regex + exception block) for storage folder and realtime.topic() parsing.
