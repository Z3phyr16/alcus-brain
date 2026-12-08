---
id: f67966d5-743a-40f0-a41e-41216fab3b18
title: "npm ci fails in worktrees: lockfile out of sync"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:60f4d874-686e-489b-8bc2-2ea8cbb5b092/local-shell-note"
createdAt: 2026-12-08T15:42:43.965Z
updatedAt: 2026-12-08T15:42:43.965Z
---
package-lock.json lacks @emnapi/core and @emnapi/runtime, so `npm ci` fails with EUSAGE. Use `npm install --ignore-scripts --no-package-lock` to get node_modules without touching the lockfile.
