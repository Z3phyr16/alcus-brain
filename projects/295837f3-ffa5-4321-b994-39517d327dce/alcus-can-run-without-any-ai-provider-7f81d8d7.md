---
id: 7f81d8d7-5be1-4f59-9194-86671b368b42
title: "ALCUS can run without any AI provider"
tags: ["setup", "providers", "ui"]
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:d1cbba18-3387-495e-a0f8-8345881275f7"
createdAt: 2026-12-15T12:14:47.907Z
updatedAt: 2026-12-15T12:14:47.907Z
---
App.tsx opens the app via startupGate(statuses, skipped) in src/renderer/src/lib/ai-setup.ts: 'app' when any provider is ready or the user chose 'Continue without AI' (localStorage alcus.skipAiSetup). NoAiBanner shows on every launch with no ready provider (session-only dismiss); NoAiHint covers the chat/Lead composer and agent model picker. Code that assumes a ready provider in the main app is no longer safe.
