---
id: abe036ec-68bb-4f15-b315-55f008d3680c
title: "ALCUS phase 3: collaboration layout"
tags: ["supabase", "realtime", "sync", "alcus"]
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:7620e702-8ed5-423e-9b85-b8119e2dccbc"
createdAt: 2026-12-14T12:45:19.095Z
updatedAt: 2026-12-14T12:45:19.095Z
---
Phase 3 lives in src/main/services/collab/: file-sync.ts (design/ folder sync via project_files rows + content-addressed blobs in the 'project-files' bucket, versioned commit_file with 'conflict:' -> conflict copy '<name>-conflict-<ts><ext>'), team.ts and presence.ts (team_messages RPCs; private Realtime channel 'project:<cloudId>'), mirror.ts (read-only mirrors of conversations/messages/plans, fed by tapping emit() in index.ts plus withMirror for rename/delete/reset). Per-project local state is in app_setting keys collab.files.<id>, collab.mirror.<id>, collab.teamRead.<id>, cloud.access.<id>, removed by exact key on unlink (forgetLocalState). Renderer selects team chat and mirrored chats by id prefixes 'team-chat:' and 'mirror-chat:'. SQL in supabase/migrations/0003_collab.sql is guarded by tests/unit/collab-sql-contract.test.ts. Renderer lib files imported by unit tests must be added to tsconfig.node.json include.
