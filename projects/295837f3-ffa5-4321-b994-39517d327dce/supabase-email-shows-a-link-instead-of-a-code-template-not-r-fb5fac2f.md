---
id: fb5fac2f-0cef-4659-8d0b-1866f22c89d9
title: "Supabase email shows a link instead of a code = template not replaced"
tags: ["supabase", "email", "smtp", "brevo"]
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:27976268-683a-47bd-916e-98756c45a5a3"
createdAt: 2026-12-15T11:45:18.162Z
updatedAt: 2026-12-15T11:45:18.162Z
---
If ALCUS signup or reset emails show 'Confirm email address' (a link) instead of a code, the Supabase dashboard templates were never replaced with the {{ .Token }} versions in supabase/README.md. That needs custom SMTP. The project already uses Brevo, so use smtp-relay.brevo.com:587 with the Brevo SMTP login (xxx@smtp-brevo.com) and an SMTP key, which is not the API key. Custom SMTP lowers the default email rate limit; raise it under Authentication > Rate Limits.
