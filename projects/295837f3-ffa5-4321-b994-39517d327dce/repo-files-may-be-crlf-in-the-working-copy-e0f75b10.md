---
id: e0f75b10-5f1e-4d7a-8e95-fb4eed86060f
title: "Repo files may be CRLF in the working copy"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:7620e702-8ed5-423e-9b85-b8119e2dccbc/file-sync"
createdAt: 2026-12-14T12:07:45.623Z
updatedAt: 2026-12-14T12:07:45.623Z
---
.gitattributes forces eol=lf and prettier uses endOfLine lf, but some working-copy files (ipc.ts) had CRLF. Run prettier --write on touched files to avoid format warnings.
