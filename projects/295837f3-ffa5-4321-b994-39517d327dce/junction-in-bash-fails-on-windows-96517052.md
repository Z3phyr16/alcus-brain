---
id: 96517052-8bdb-4a07-a516-3639473701e4
title: "Junction in bash fails on Windows"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:f4b1573f-5929-45bd-85cd-4641ed9f65b0/ds-agent"
createdAt: 2026-12-29T07:57:22.935Z
updatedAt: 2026-12-29T07:57:22.935Z
---
Creating the node_modules junction via cmd //c mklink in Git Bash mangles the backslash path into a broken link; use PowerShell cmd /c mklink /J and remove with cmd /c rmdir.
