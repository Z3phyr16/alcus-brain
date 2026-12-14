---
id: 6fbb47ac-0a97-477b-9c76-f0e06b851004
title: "markRead should use server time"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:7620e702-8ed5-423e-9b85-b8119e2dccbc/team-presence"
createdAt: 2026-12-14T12:12:47.473Z
updatedAt: 2026-12-14T12:12:47.473Z
---
Store the newest message's created_at (server clock) as the read marker instead of Date.now(), so client clock skew cannot show read messages as unread.
