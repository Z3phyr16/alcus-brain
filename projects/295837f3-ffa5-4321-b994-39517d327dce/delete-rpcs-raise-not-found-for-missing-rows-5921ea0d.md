---
id: 5921ea0d-d027-44b8-8921-0dd0985e2059
title: "Delete RPCs raise not_found for missing rows"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:7620e702-8ed5-423e-9b85-b8119e2dccbc/mirroring"
createdAt: 2026-12-14T12:28:21.928Z
updatedAt: 2026-12-14T12:28:21.928Z
---
delete_mirrored_conversation and delete_mirrored_plan raise 'not_found:' when the row is already gone, so the client must treat that code as success when sweeping deletes.
