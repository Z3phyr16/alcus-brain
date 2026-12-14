---
id: d1037269-7fbc-4cd8-a834-03834cc2df0e
title: "Junction node_modules from Git Bash mangles backslashes"
tags: ["windows", "worktree"]
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:0d42659a-2dcc-4da0-98fc-80a15270e552/cloud-ui"
createdAt: 2026-12-14T10:56:24.633Z
updatedAt: 2026-12-14T10:56:24.633Z
---
`cmd //c mklink //J` from Git Bash with D:\ paths produced a broken link (backslashes eaten). Use PowerShell: `cmd /c mklink /J node_modules D:\...\node_modules`, and `cmd /c rmdir node_modules` to remove.
