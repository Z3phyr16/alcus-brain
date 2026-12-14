---
id: 448ec6b0-c109-44f1-8dd8-f139719f27db
title: "citext regex is case-insensitive"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:065efee5-8982-4979-8ce1-4b1ee2d9a366/supabase-schema"
createdAt: 2026-12-14T06:42:31.483Z
updatedAt: 2026-12-14T06:42:31.483Z
---
With a citext column, `username ~ '^[a-z0-9_]{3,24}$'` matches uppercase too (citext ~ is case-insensitive), so the check constraint does not reject 'Bob'; uniqueness is still case-insensitive. is_username_available takes text and tests the regex on text, so it is stricter than the column check.
