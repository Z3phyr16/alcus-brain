---
id: b50525f2-2917-42fb-9aa2-b24fb9d8a1a9
title: "Live agent/assignment events"
tags: ["agents", "events", "design"]
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:f4b1573f-5929-45bd-85cd-4641ed9f65b0"
createdAt: 2026-12-29T08:06:42.202Z
updatedAt: 2026-12-29T08:06:42.202Z
---
IPC handlers emit 'agent:changed' (create/update/delete/import) and 'assignment:changed' (assign/unassign). Design and Diagrams agent panels refetch on them; lib/designer-pickup.ts auto-assigns the newest UI/UX Designer once per project+agent (Undo remembered in localStorage), never in view-only.
