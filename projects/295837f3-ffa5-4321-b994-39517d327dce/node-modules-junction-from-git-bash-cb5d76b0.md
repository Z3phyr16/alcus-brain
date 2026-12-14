---
id: cb5d76b0-c77f-49ac-8f95-f60906880f04
title: "node_modules junction from Git Bash"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:7620e702-8ed5-423e-9b85-b8119e2dccbc/team-ui"
createdAt: 2026-12-14T12:16:32.196Z
updatedAt: 2026-12-14T12:16:32.196Z
---
cmd //c mklink //J with a backslash path from Git Bash created a broken junction (npx tsc not found). Create it from PowerShell with New-Item -ItemType Junction, which needs the target inside the allowed directories.
