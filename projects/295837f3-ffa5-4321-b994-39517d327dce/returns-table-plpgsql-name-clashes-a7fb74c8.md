---
id: a7fb74c8-6583-429c-8bb7-f2735ba518fd
title: "RETURNS TABLE plpgsql name clashes"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:0d42659a-2dcc-4da0-98fc-80a15270e552/cloud-schema"
createdAt: 2026-12-14T09:08:29.569Z
updatedAt: 2026-12-14T09:08:29.569Z
---
In plpgsql functions with RETURNS TABLE, output column names become variables and clash with column names in queries; add '#variable_conflict use_column' at the top of the body.
