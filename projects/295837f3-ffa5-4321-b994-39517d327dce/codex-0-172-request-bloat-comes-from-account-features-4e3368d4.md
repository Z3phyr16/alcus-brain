---
id: 4e3368d4-7055-4d18-b86e-67dc64a6bec5
title: "Codex 0.172 request bloat comes from account features"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:011dc218-3590-4a5a-8c25-fb574750f320/local-lean-codex"
createdAt: 2026-12-08T05:39:16.643Z
updatedAt: 2026-12-08T05:39:16.643Z
---
Local Codex requests were ~100k tokens due to remote ChatGPT plugins/apps tools, not the prompt. `--disable apps --disable plugins --disable remote_plugin ...` (equivalent to -c features.X=false) on `codex exec` drops it to ~1.6k; shell tool still works.
