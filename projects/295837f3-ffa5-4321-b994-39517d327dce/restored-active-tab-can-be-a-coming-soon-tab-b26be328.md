---
id: b26be328-645b-4172-9a04-3cd936bb8e0c
title: "Restored active tab can be a coming-soon tab"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:8710441c-5dc8-46b0-95ee-bbef498e4204/secpg-tab"
createdAt: 2026-12-08T08:58:06.894Z
updatedAt: 2026-12-08T08:58:06.894Z
---
workspace-memory.ts accepts any id in WORKSPACE_TABS, so a saved or initialTab of 'diagrams' (and now 'security') opened an empty panel. WorkspaceScreen now maps tabs with a comingSoon entry to 'chat' at startup.
