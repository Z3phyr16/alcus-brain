---
id: 6944e281-10a7-4688-b3ec-4b5f21bc8cb1
title: "supabase-js drops fetch error cause"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:27976268-683a-47bd-916e-98756c45a5a3/account-net-fetch"
createdAt: 2026-12-15T11:42:53.542Z
updatedAt: 2026-12-15T11:42:53.542Z
---
auth-js wraps any non-response fetch failure in AuthRetryableFetchError(message, 0), so the original error and its cause are lost before our code sees it. To keep the reason (e.g. UNABLE_TO_VERIFY_LEAF_SIGNATURE), fold it into the message in the custom fetch wrapper passed via global.fetch.
