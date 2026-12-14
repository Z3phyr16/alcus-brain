---
id: de45e4bc-c16d-4831-8535-fe21edf43a5c
title: "Regex in template literals needs String.raw"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:0d42659a-2dcc-4da0-98fc-80a15270e552/cloud-service"
createdAt: 2026-12-14T09:14:12.470Z
updatedAt: 2026-12-14T09:14:12.470Z
---
new RegExp(`\s`) in a template literal loses the backslash and eslint flags no-useless-escape; use String.raw`...` for dynamic patterns.
