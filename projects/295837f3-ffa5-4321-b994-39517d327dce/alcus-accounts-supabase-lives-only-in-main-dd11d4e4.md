---
id: dd11d4e4-dd24-474d-9bb4-e791e1c1925e
title: "ALCUS accounts: Supabase lives only in main"
tags: ["supabase", "auth", "accounts", "electron"]
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:065efee5-8982-4979-8ce1-4b1ee2d9a366"
createdAt: 2026-12-14T06:54:04.635Z
updatedAt: 2026-12-14T06:54:04.635Z
---
Optional accounts (phase 1 of online ALCUS) use Supabase Auth from src/main/services/account/ only; the renderer calls account:* IPC channels and never sees tokens (CSP connect-src stays 'self'; img-src allows the Supabase origin for avatars). The session is a safeStorage-encrypted file in userData; memory only if encryption is unavailable. Email verification and password reset use typed OTP codes (verifyOtp 'signup' / 'recovery'), so the Supabase email templates must show {{ .Token }}. Signed-in state comes from status.signedIn only; profile may be null (offline / missing row). SQL lives in supabase/migrations and is run by hand in the SQL Editor (no CLI or service_role key). Login stays optional; a collaboration subscription is planned later.
