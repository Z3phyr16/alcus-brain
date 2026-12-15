---
id: 1ea782c4-c0f9-45b3-8cc2-a7db3d84a06a
title: "react-refresh lint warning on exported helpers"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:f0a7d57f-cbf3-4d27-a704-4a79fae042bc/ai-list"
createdAt: 2026-12-15T11:57:54.426Z
updatedAt: 2026-12-15T11:57:54.426Z
---
Exporting a non-component from a component file (e.g. usageFillClass from AccountCard.tsx) triggers react-refresh/only-export-components; put shared helpers in lib/.
