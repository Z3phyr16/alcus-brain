---
id: 453d14dd-c762-4ba7-95c8-44c5d9fa0096
title: "Presence dedupe needs per-meta data"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:7620e702-8ed5-423e-9b85-b8119e2dccbc/team-presence"
createdAt: 2026-12-14T12:12:47.462Z
updatedAt: 2026-12-14T12:12:47.462Z
---
Realtime presenceState() returns {key: metas[]}; with key=userId several windows of one user appear as multiple metas under one key. Track {tab, since, at} and pick the newest 'at' for tab and the earliest 'since'.
