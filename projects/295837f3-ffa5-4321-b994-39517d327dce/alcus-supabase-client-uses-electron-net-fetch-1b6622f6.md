---
id: 1b6622f6-2966-4121-b45f-3277648a52df
title: "ALCUS Supabase client uses Electron net.fetch"
tags: ["electron", "supabase", "errors", "network"]
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:27976268-683a-47bd-916e-98756c45a5a3"
createdAt: 2026-12-15T11:45:18.164Z
updatedAt: 2026-12-15T11:45:18.164Z
---
createAccountClient takes an optional fetch, and main passes electronFetch, which wraps net.fetch, so Supabase traffic follows the system proxy and certificate store. Errors: 5xx maps to 'unknown' with a 'not responding' message, not 'network'. net::ERR_* and fetch failures map to 'network', with a scrubbed reason in AppError.details that toAccountError shows as detail. The cloud offline fallbacks rely on isNetworkError, so any new transport error shapes must still classify as 'network'.
