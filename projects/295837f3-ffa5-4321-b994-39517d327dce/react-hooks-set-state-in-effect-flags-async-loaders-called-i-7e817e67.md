---
id: 7e817e67-6678-45a2-87a7-a4eb2e6339ac
title: "react-hooks/set-state-in-effect flags async loaders called in effects"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:0d42659a-2dcc-4da0-98fc-80a15270e552/cloud-ui"
createdAt: 2026-12-14T10:56:24.635Z
updatedAt: 2026-12-14T10:56:24.635Z
---
Calling a useCallback loader that calls setState from useEffect triggers the lint error; inline the promise chain with a stale flag inside the effect instead.
