---
id: 5f942cde-5e2e-46d9-9899-839a5f3f8ca1
title: "Contract-test regexes for 0003"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:7620e702-8ed5-423e-9b85-b8119e2dccbc/collab-qa"
createdAt: 2026-12-14T12:44:47.844Z
updatedAt: 2026-12-14T12:44:47.844Z
---
collab-sql-contract.test.ts parses 'create or replace function public.x(...) ... $$;' blocks and matches rpc(/callRpc( calls in the collab services; file-sync uses callRpc, so a plain rpc( regex misses commit_file/delete_file.
