---
id: caa4b32f-e34e-4955-8d12-39c40d867939
title: "Verify pen-test reports against code before fixing"
tags: ["security", "process"]
scope: global
projectId: null
source: "plan:19e92695-44b0-42ce-92d1-19eb158ae406"
createdAt: 2026-12-09T16:29:59.797Z
updatedAt: 2026-12-09T16:29:59.797Z
---
Automated or LLM red-team reports can be generic and wrong (e.g. claimed user enumeration and localStorage tokens that the code explicitly prevents). Grep the actual flow first, then fix only confirmed findings.
