---
id: 299dedbb-4d57-4b61-82ac-416400bee731
title: "Don't pass TS test strings through python heredocs"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:60f4d874-686e-489b-8bc2-2ea8cbb5b092/local-shell-note"
createdAt: 2026-12-08T15:42:43.968Z
updatedAt: 2026-12-08T15:42:43.968Z
---
Writing test code with '\n' and regex literals through a python heredoc turned the escapes into real newlines and broke the file; use the Edit tool for these edits.
