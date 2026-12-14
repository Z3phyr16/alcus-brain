---
id: 41055050-674c-494f-bca0-b43a28860ce2
title: "ALCUS phase 2: cloud project access model"
tags: ["supabase", "permissions", "cloud", "alcus"]
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:0d42659a-2dcc-4da0-98fc-80a15270e552"
createdAt: 2026-12-14T11:10:07.007Z
updatedAt: 2026-12-14T11:10:07.007Z
---
Shared projects live in Supabase (supabase/migrations/0002_cloud_projects.sql): cloud_projects, project_members, project_invites; clients only SELECT, every write is a security definer RPC (no direct update path). Local project.cloud_project_id links a folder to a cloud project. Per-tab access (chat, git, terminal, ide, design, diagrams, board; none/view/edit; presets in src/shared/cloud.ts) is resolved in main by cloud:access (cached in app_setting under cloud.access.<id> for offline) and applied in the renderer via lib/project-access.ts (useProjectAccess, useReadOnly(tab)); Design/Diagrams take a readOnly prop. tests/unit/cloud-sql-contract.test.ts keeps the hand-run SQL and the service in sync. Enforcement for local tabs is client-side; code access is the git host's job.
