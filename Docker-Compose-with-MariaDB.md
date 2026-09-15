# MariaDB Docker stack

This stack runs MariaDB 11.8 beside the Caelestis backend and dashboard. Use it when MariaDB is the
database you already operate.

## Compose files

Use the base file and MariaDB overlay together.

~~~sh
docker compose -f compose.yaml -f deploy/compose/mariadb.yaml \
  up --build -d --wait
~~~

The overlay sets the backend's MariaDB connection. Do not also set `DB_ADAPTER`, `MARIADB_HOST`, or
`MARIADB_PASSWORD` by hand in `.env`.

## Required configuration

| Variable | Purpose |
| --- | --- |
| `ADMIN_TOKEN` | Private bootstrap administrator token. |
| `CAELESTIS_READ_TOKEN` | Different private token used by the dashboard. |
| `SEASON` | Current Wplace season. |
| `MARIADB_PASSWORD` | Password for the private `caelestis` MariaDB user. |

Generate the two Caelestis tokens separately with `openssl rand -hex 32`.

## What persists

| Data | Compose volume | Keep it for |
| --- | --- | --- |
| MariaDB records and coordinator state | `mariadb` | Shared templates, progress, tokens, and jobs. |
| Filesystem application objects | `objects` | Artwork, tile blobs, and social images. |
| Application local files | `data` | Data that stays with this Compose project. |

Back up the MariaDB database and `objects` together. See [Storage and backups](Storage-and-backups).

## Operations

~~~sh
docker compose -f compose.yaml -f deploy/compose/mariadb.yaml ps
docker compose -f compose.yaml -f deploy/compose/mariadb.yaml logs -f
docker compose -f compose.yaml -f deploy/compose/mariadb.yaml down
~~~

Caelestis keeps one ownership session with a writable MariaDB primary. Run one backend. If that
session disconnects, the backend stops instead of accepting writes against an uncertain owner.

Add [S3 object storage](S3-object-storage) when objects should not live on the Docker host.
