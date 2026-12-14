---
id: d769d5c7-194d-4411-b82d-2070174dbc87
title: "Worktree node_modules junction in PowerShell"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:7620e702-8ed5-423e-9b85-b8119e2dccbc/mirroring"
createdAt: 2026-12-14T12:28:21.929Z
updatedAt: 2026-12-14T12:28:21.929Z
---
From Bash, `cmd /c mklink /J` silently did nothing in a worktree; New-Item -ItemType Junction in PowerShell worked. Remove with `cmd /c rmdir node_modules`.
