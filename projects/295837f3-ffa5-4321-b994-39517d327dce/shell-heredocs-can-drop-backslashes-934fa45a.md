---
id: 934fa45a-bd1a-4e02-a444-fd12c4fa0c32
title: "Shell heredocs can drop backslashes"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:7620e702-8ed5-423e-9b85-b8119e2dccbc/file-sync"
createdAt: 2026-12-14T12:07:45.610Z
updatedAt: 2026-12-14T12:07:45.610Z
---
A bash heredoc via the Bash tool on Windows turned a regex char class [\\:...] into [\:...], silently removing the backslash check; tests still passed because other rules rejected the same input. Re-read written regexes with backslashes and add a test case that only that rule can reject.
