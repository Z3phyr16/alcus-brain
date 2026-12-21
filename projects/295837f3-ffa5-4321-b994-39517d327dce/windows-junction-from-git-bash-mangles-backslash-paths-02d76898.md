---
id: 02d76898-7823-4b5c-8bc7-78908b8fa42d
title: "Windows junction from Git Bash mangles backslash paths"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:cf5c695c-8e3b-4fd5-9c08-f19d28bef9e1/selection-colors"
createdAt: 2026-12-21T08:38:09.897Z
updatedAt: 2026-12-21T08:38:09.897Z
---
cmd //c mklink //J node_modules D:\path from Git Bash drops the backslashes; use powershell -c "cmd /c mklink /J node_modules D:\..." instead.
