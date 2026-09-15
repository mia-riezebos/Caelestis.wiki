# PostgreSQL Docker stack

This stack runs PostgreSQL beside the Caelestis backend and dashboard. Use it when you want a
database server without moving the application into Kubernetes.

## Compose files

Use the base file and PostgreSQL overlay together.

~~~sh
docker compose -f compose.yaml -f deploy/compose/postgres.yaml \
  up --build -d --wait
~~~

The overlay configures the backend for PostgreSQL. Do not also set `DB_ADAPTER`, `PGHOST`, or
`PGPASSWORD` by hand in `.env`.

## Required configuration

Set these values in `.env` before starting.

| Variable | Purpose |
| --- | --- |
| `ADMIN_TOKEN` | Private bootstrap administrator token. |
| `CAELESTIS_READ_TOKEN` | Different private token used by the dashboard. |
| `SEASON` | Current Wplace season. |
| `POSTGRES_PASSWORD` | Password for the private `caelestis` PostgreSQL user. |

Generate both Caelestis tokens separately with `openssl rand -hex 32`.

## What persists

| Data | Compose volume | Keep it for |
| --- | --- | --- |
| PostgreSQL records and coordinator state | `postgres` | Shared templates, progress, tokens, and jobs. |
| Filesystem application objects | `objects` | Artwork, tile blobs, and social images. |
| Application local files | `data` | Data that stays with this Compose project. |

Back up the PostgreSQL database and `objects` from the same point in time. See
[Storage and backups](Storage-and-backups).

## Operations

Use the same files for every command.

~~~sh
docker compose -f compose.yaml -f deploy/compose/postgres.yaml ps
docker compose -f compose.yaml -f deploy/compose/postgres.yaml logs -f
docker compose -f compose.yaml -f deploy/compose/postgres.yaml down
~~~

The database stays private to the Compose network. For remote access, put an HTTPS reverse proxy in
front of the dashboard and forward WebSocket upgrades.

For PostgreSQL managed by CNPG instead of Compose, use the [CNPG Docker stack](Docker-Compose-with-CNPG).
