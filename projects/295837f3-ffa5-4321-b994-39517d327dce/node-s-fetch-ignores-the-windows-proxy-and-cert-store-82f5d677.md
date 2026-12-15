---
id: 82f5d677-47ef-4145-8a53-56c3e166451a
title: "Node's fetch ignores the Windows proxy and cert store"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:27976268-683a-47bd-916e-98756c45a5a3/account-net-fetch"
createdAt: 2026-12-15T11:42:53.543Z
updatedAt: 2026-12-15T11:42:53.543Z
---
Main-process supabase-js uses undici fetch, which fails behind antivirus HTTPS scanning, corporate proxies or VPNs while browsers work. Electron net.fetch uses Chromium's network stack and fixes it; it is only usable after app ready.
