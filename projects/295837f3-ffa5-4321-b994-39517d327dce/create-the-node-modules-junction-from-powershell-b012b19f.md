---
id: b012b19f-3e30-4ade-9807-64f95173841f
title: "Create the node_modules junction from PowerShell"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:cf5c695c-8e3b-4fd5-9c08-f19d28bef9e1/inspector-room"
createdAt: 2026-12-21T08:34:42.959Z
updatedAt: 2026-12-21T08:34:42.959Z
---
In Git Bash, cmd //c mklink /J mangles a Windows target path and the backslashes are lost. Use PowerShell New-Item -ItemType Junction and remove it with (Get-Item node_modules).Delete().
