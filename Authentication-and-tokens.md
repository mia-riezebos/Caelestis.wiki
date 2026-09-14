# Authentication and tokens

A Caelestis server can be open for reading or require a token. Tokens use a simple ladder: a higher
scope includes the permissions below it.

| Scope | Use it for |
| --- | --- |
| **read** | Viewing published templates, progress, and the dashboard. |
| **report** | Reading plus normal paint and tile reports, presence, favourites, and a painter's own claims. |
| **admin** | All report permissions plus server templates, token management, administration, and unpublished views. |

Give people the smallest scope that lets them work. A read token cannot write counters. A report
token cannot mint itself into an administrator.

![An administrator server connection with access-token controls.](images/settings/access-tokens.png)

## Bootstrap administrator token

Set **ADMIN_TOKEN** in the server environment before the first start. It is the recovery credential
for the server. Keep it private. The API stores only its digest and never returns the original value.

Administrators can create labelled access tokens in the userscript Settings. Revoke a token as soon
as the person, device, or integration no longer needs it. Revocation stops future access. It does not
rewrite historical paint or tile reports that already reached the server.

## Frontend read token

A separate-container deployment needs **CAELESTIS_READ_TOKEN**. It must name an active **read** token
on the backend. It lets the frontend read the server while keeping **ADMIN_TOKEN** out of the
frontend container.

Use a different value from **ADMIN_TOKEN**. If the read token is revoked, the frontend fails its
readiness check until you replace it with an active read-only token.

## Open access

Set **OPEN_ACCESS=true** only when anonymous readers should see published work. Open access grants
read access only. It never grants reporting or administration. Token holders keep their real scope
on an open server.

## Keep secrets out of the wrong places

- Keep tokens out of Git, screenshots, browser-console logs, and issue comments.
- Put Docker secrets in a private **.env** file or your deployment secret store.
- Put Kubernetes secrets in Kubernetes Secrets or an external secret manager.
- Give a dashboard reader a read token, not an administrator token.
- Send a suspected token leak through the [security process](https://github.com/mia-riezebos/Caelestis/security/policy).

For endpoint and compatibility details, see the [backend API versioning reference](https://github.com/mia-riezebos/Caelestis/blob/main/docs/backend-api-versioning.md).
