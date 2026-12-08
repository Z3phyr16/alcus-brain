---
id: f60ae8bd-08b1-4fa3-b65a-5adfd5de7bf7
title: "Python heredoc edits of \\n in TS sources"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:b7d15623-c87b-4f66-bd05-d4278cf8ad8a/local-recover"
createdAt: 2026-12-08T16:26:49.578Z
updatedAt: 2026-12-08T16:26:49.578Z
---
When patching TS files from a python heredoc, a '\n' inside a replacement string becomes a real newline; use chr(92)+'n' or edit with the Edit tool. Files here are CRLF; open(newline='') preserves them.
