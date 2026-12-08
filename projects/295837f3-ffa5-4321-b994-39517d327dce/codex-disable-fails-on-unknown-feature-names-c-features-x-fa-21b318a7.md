---
id: 21b318a7-2511-41ce-bd2e-e877b45c9b82
title: "Codex --disable fails on unknown feature names; -c features.X=false doesn't"
tags: ["codex", "cli", "local-ai"]
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:011dc218-3590-4a5a-8c25-fb574750f320"
createdAt: 2026-12-08T05:41:32.142Z
updatedAt: 2026-12-08T05:41:32.142Z
---
`codex exec --disable <name>` exits with 'Unknown feature flag: <name>' if that Codex version lacks the feature (checked on 0.172.0). `-c features.<name>=false` ignores unknown names. Use the -c form for feature switches ALCUS sends, so a Codex update can't break every run.
