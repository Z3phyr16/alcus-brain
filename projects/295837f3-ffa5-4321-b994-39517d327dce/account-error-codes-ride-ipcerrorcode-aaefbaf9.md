---
id: aaefbaf9-2ea2-48ea-a56a-b58a551c3bca
title: "Account error codes ride IpcErrorCode"
tags: []
scope: project
projectId: 295837f3-ffa5-4321-b994-39517d327dce
source: "plan:065efee5-8982-4979-8ce1-4b1ee2d9a366/account-service"
createdAt: 2026-12-14T06:47:28.762Z
updatedAt: 2026-12-14T06:47:28.762Z
---
ACCOUNT_ERROR_CODES (src/shared/account.ts) are spread into IPC_ERROR_CODES so AppError('invalid_credentials', msg) reaches the renderer as error.code.
