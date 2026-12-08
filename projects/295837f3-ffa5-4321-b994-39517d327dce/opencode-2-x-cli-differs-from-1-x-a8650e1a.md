---
id: a8650e1a-1385-4a34-ab1e-6bbc0a838bb7
title: "OpenCode 2.x CLI differs from 1.x"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:ef94f735-e9f1-49c3-8db1-257f5bd57223/opencode-v2-models"
createdAt: 2026-12-08T05:29:49.822Z
updatedAt: 2026-12-08T05:29:49.822Z
---
2.x is a Rust CLI (packages/cli-rs in anomalyco/opencode). `models` takes no flags or provider (prints all providers' ids); `run` has no --dir and --log-level only accepts lowercase. Unknown flags give 'Unrecognized flag: X in command Y'.
