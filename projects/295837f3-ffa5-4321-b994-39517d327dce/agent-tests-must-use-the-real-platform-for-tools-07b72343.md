---
id: 07b72343-581f-4d70-acbc-1babacaa6e89
title: "Agent tests must use the real platform for tools"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:b7d15623-c87b-4f66-bd05-d4278cf8ad8a/local-loop"
createdAt: 2026-12-08T16:18:53.700Z
updatedAt: 2026-12-08T16:18:53.700Z
---
runAgent's platform dep also picks the shell for run_command. A test that passes platform 'linux' on Windows spawns /bin/sh and fails; only the system-prompt note test should force win32.
