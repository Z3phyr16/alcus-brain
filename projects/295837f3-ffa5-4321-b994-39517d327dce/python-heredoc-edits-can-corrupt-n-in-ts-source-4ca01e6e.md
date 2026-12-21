---
id: 4ca01e6e-1e86-4367-a595-95a1700eb8c5
title: "Python heredoc edits can corrupt '\\n' in TS source"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:cf5c695c-8e3b-4fd5-9c08-f19d28bef9e1/text-resizing"
createdAt: 2026-12-21T08:45:12.178Z
updatedAt: 2026-12-21T08:45:12.178Z
---
Replacing code containing split('\n') via a python heredoc script wrote a literal newline into the string (or silently didn't match). Use the Edit tool for lines containing backslash escapes and grep for "split('$" afterwards.
