---
id: 340bb61e-c1e7-4a6f-8afb-9c1e92372582
title: "Python heredoc edits: \\1 and \\n in non-raw strings"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:ae640182-7572-42ee-bca3-e16b19fab51c/local-textmode"
createdAt: 2026-12-08T17:07:04.153Z
updatedAt: 2026-12-08T17:07:04.153Z
---
When patching TS/regex sources via python scripts, use raw strings: '\1' becomes \x01 (eslint no-control-regex) and '\n' becomes a real newline inside quoted JS strings. Also check cwd: a failed `cd x && python` silently skips the script.
