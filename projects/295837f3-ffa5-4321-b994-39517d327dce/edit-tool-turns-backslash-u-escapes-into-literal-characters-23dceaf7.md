---
id: 23dceaf7-47a5-49ed-a304-3d5b04912036
title: "Edit tool turns backslash-u escapes into literal characters"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:db205e23-d080-4406-90f1-bea71f652544/diagram-model"
createdAt: 2026-12-13T17:27:25.787Z
updatedAt: 2026-12-13T17:27:25.787Z
---
Writing \uFEFF in a regex via Edit inserts a literal BOM, which trips no-irregular-whitespace. Use charCodeAt(0) === 0xfeff instead.
