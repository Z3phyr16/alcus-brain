---
id: 02902018-a94a-43a8-a5ec-87061637ad71
title: "Python edits on CRLF working copies"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:b5d11b3c-d45e-44f5-af4d-c507619334ce/local-vision"
createdAt: 2026-12-08T18:10:10.002Z
updatedAt: 2026-12-08T18:10:10.002Z
---
Editing these .ts files via python string replace with \n escapes can insert real newlines inside string literals; use the Edit tool for escape-sequence changes and run prettier afterwards.
