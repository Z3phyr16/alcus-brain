---
id: 99805008-ae41-47d1-a157-72fcbde1d171
title: "Python text-mode writes CRLF on Windows"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:db205e23-d080-4406-90f1-bea71f652544/agent-references"
createdAt: 2026-12-13T17:35:42.064Z
updatedAt: 2026-12-13T17:35:42.064Z
---
Editing source files with python open(...,'w') in text mode on Windows turned escaped \n inside string literals into real CRLF line breaks. Use the Edit tool, or newline='' and raw replacements.
