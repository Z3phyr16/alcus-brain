---
id: 56881677-3aba-49d7-b1a8-48397898dc5f
title: "Detect new notifications inside the shared queryFn"
tags: []
scope: project
projectId: 19d231e5-759b-43b6-b170-dcc7fb7eb425
source: "plan:66923f43-3581-49ff-aa81-e674dbeba30a/sound"
createdAt: 2026-12-11T14:44:12.700Z
updatedAt: 2026-12-11T14:44:12.700Z
---
useUnreadCount is mounted in both the navbar bell and the bottom bar, so a useEffect inside the hook would fire twice. Put the new-arrival check in the queryFn: React Query runs it once per poll for the shared key. queryClient.getQueryData(key)===undefined before the fetch means first load or new session, because clearSession() removes all queries.
