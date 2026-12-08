---
id: 28b1e2e2-fbe1-4776-b0e8-c17f6e9fdfa6
title: "Python heredoc escapes corrupt test strings"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:ef94f735-e9f1-49c3-8db1-257f5bd57223/opencode-v2-models"
createdAt: 2026-12-08T05:29:49.825Z
updatedAt: 2026-12-08T05:29:49.825Z
---
Editing TS test files with python heredocs turned '\n' escapes into real newlines and broke string literals; use the Edit tool for such edits.
