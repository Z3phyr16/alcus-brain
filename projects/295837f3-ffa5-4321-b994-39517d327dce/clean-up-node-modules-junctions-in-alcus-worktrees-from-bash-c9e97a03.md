---
id: c9e97a03-dd76-4486-94ea-9ab1e7797fed
title: "Clean up node_modules junctions in ALCUS worktrees from Bash"
tags: ["worktree", "windows", "node_modules"]
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:db205e23-d080-4406-90f1-bea71f652544"
createdAt: 2026-12-13T18:21:06.157Z
updatedAt: 2026-12-13T18:21:06.157Z
---
Agents often leave a node_modules junction in their worktree. From Git Bash, `cmd //c rmdir <path>` with backslash-escaped paths failed with 'The system cannot find the path specified'. PowerShell works: check (Get-Item $p -Force).LinkType -eq 'Junction', then run cmd /c rmdir "$p", which removes only the link and leaves the real node_modules untouched.
