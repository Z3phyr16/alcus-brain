---
id: 26c4b94e-5cc7-4f05-9df3-2048f4a46278
title: "syncNow runs two full passes on first call"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:7620e702-8ed5-423e-9b85-b8119e2dccbc/zoom-and-sync-paths"
createdAt: 2026-12-14T12:39:42.166Z
updatedAt: 2026-12-14T12:39:42.166Z
---
In file-sync, the first syncNow starts the runtime (which runs a full pass) and then runs another, so RPC call counts in tests double; assert deltas between syncNow calls instead of absolute counts.
