---
id: aa3aad0a-0a00-4f64-8f2c-252d45a6332f
title: "net.fetch errors are net::ERR_ messages"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:27976268-683a-47bd-916e-98756c45a5a3/account-net-fetch"
createdAt: 2026-12-15T11:44:32.062Z
updatedAt: 2026-12-15T11:44:32.062Z
---
Electron net.fetch rejects with TypeError('net::ERR_...') (no 'fetch failed'); classifiers must match /net::ERR_/ in message and cause. postgrest-js returns message '<name>: <message>' so match unanchored.
