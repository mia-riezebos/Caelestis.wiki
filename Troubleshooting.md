# Troubleshooting

Start with the small thing that can explain the symptom. Do not rotate credentials, delete data, or
reinstall the server until the narrow check fails.

## The userscript does not appear

1. Confirm that your userscript manager lists Caelestis as enabled.
2. Reload Wplace after installing or updating the script.
3. Check that the page is Wplace itself, not a copied map or an unsupported embedded view.
4. Open the browser console only if you need a report. Turn on **Debug logging** in Caelestis Settings
   first, then remove tokens and private data before sharing output.

## A server will not connect

1. Check the exact server address. When you enter a site origin, Caelestis normally uses its
   **/backend** path.
2. Confirm that a remote server uses HTTPS and forwards WebSocket upgrades.
3. Check the token scope. A private dashboard needs **read**. Painting, presence, and claims need
   **report** or **admin**.
4. Ask the server owner whether the token was revoked or the server is in maintenance.

For a local Compose install, the normal userscript address is http://localhost:3000/backend.

![The server address field in userscript Settings.](images/settings/server-connection.png)

## Progress looks stale

Progress comes from tile observations and accepted activity reports. The map can change before the
server sees its next tile. Check that **Report my activity** and **Share tiles** are enabled for the
server template you are painting.

A coverage gap means the server has not observed every relevant source pixel. It does not mean the
template is complete or broken. Give an active server time to scan, then refresh the relevant
template or dashboard view.

## Painters or claims do not show

Check **Share where I am** on the sending tab and **Show other painters** on the receiving tab. The
Painters drawer is scoped to the viewport, so someone elsewhere on the server may count online but
not appear in the nearby list.

A **read** token can view work but cannot write a claim. Claims also expire after 30 days without an
authenticated owner connection.

## The server fails to start

- Confirm that only one backend owns the database.
- Check the database connection points at a writable primary.
- For SQLite, use local or block-backed storage with working POSIX locks.
- For PostgreSQL, use a direct or session-pooled connection, not transaction pooling.
- Check the migration error before changing files. Modified migration checksums fail closed.
- Confirm that backend and frontend share the expected object storage settings.

Use the [self-hosting reference](https://github.com/mia-riezebos/Caelestis/blob/main/docs/self-hosting.md)
for exact adapter settings.

## An upgrade failed

Do not use an application-only rollback after a schema migration. Restore the pre-upgrade database
and its matching object backup, then start the previous pinned image. See
[Deployment and upgrades](Deployment-and-upgrades).

## Reporting a bug

Use the [issue forms](https://github.com/mia-riezebos/Caelestis/issues/new/choose) for a reproducible
bug. Include the userscript or server version, browser, expected result, actual result, and the
smallest safe reproduction. Remove access tokens, URLs that should stay private, user data, and
unrelated browser-console output.

![The debug logging and performance profiling controls.](images/settings/diagnostics.png)
