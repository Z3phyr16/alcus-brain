---
id: 0fa1ac5c-50d2-4f12-a8a9-4669b6d9f3ac
title: "Heredoc python edits eat backslash escapes"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:d7c86785-cd8c-4138-a324-ae111942a28b/local-attach-path"
createdAt: 2026-12-09T12:35:29.108Z
updatedAt: 2026-12-09T12:35:29.108Z
---
Writing TS source via bash heredoc + python turned \n and \\ into real newlines/single backslashes, breaking template strings and tests. Use the Edit tool for code containing escapes.
