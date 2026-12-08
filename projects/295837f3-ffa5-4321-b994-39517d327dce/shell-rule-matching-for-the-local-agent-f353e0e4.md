---
id: f353e0e4-5ad4-474f-9821-736d970d5222
title: "Shell rule matching for the local agent"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:b7d15623-c87b-4f66-bd05-d4278cf8ad8a/local-tools"
createdAt: 2026-12-08T16:12:01.080Z
updatedAt: 2026-12-08T16:12:01.080Z
---
src/shared/access.ts now exports shellRuleMatches/shellRuleCommands. They match a single command segment by prefix; tools.ts splits on ; && || | & and refuses $( ), backticks and process substitution so allow rules cannot be bypassed by chaining.
