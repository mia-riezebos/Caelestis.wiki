# Docker Compose stacks

`compose.yaml` always starts the Caelestis backend and dashboard. On its own, it uses SQLite and
filesystem object storage. Add an overlay only when you need a different database, object store, or
temporary public URL.

## Choose a stack

| Stack | Compose files | Use it when | Guide |
| --- | --- | --- | --- |
| SQLite and filesystem | `compose.yaml` | You run one server on durable local storage. | [Run with Docker](Run-with-Docker) |
| PostgreSQL and filesystem | `compose.yaml` + `deploy/compose/postgres.yaml` | You want PostgreSQL beside the application. | [PostgreSQL Docker stack](Docker-Compose-with-PostgreSQL) |
| MariaDB and filesystem | `compose.yaml` + `deploy/compose/mariadb.yaml` | You operate MariaDB 11.8. | [MariaDB Docker stack](Docker-Compose-with-MariaDB) |
| Local S3 storage | Add `deploy/compose/s3.yaml` to any database stack. | You want a local MinIO object store. | [S3 object storage](S3-object-storage) |
| Existing CNPG | `compose.yaml` + `deploy/compose/cnpg.yaml` | The app runs in Docker and CNPG runs elsewhere. | [CNPG Docker stack](Docker-Compose-with-CNPG) |
| Kubernetes | Helm chart with a CNPG or MariaDB values file. | The application runs inside your cluster. | [Kubernetes with Helm](Kubernetes-with-Helm) |

## Common setup

Start from a checkout, then create `.env` before starting any stack.

~~~sh
cp .env.example .env
openssl rand -hex 32
~~~

Put one generated value in `ADMIN_TOKEN` and a different value in
`CAELESTIS_READ_TOKEN`. Set `SEASON` to the current Wplace season. Each overlay adds only its own
database or storage settings.

The base Compose file binds the dashboard to `127.0.0.1:3000`. Set `CAELESTIS_BIND_ADDRESS`,
`CAELESTIS_HTTP_PORT`, and `ORIGIN` when a reverse proxy serves the dashboard remotely.

## Use the same files every time

Use the same `-f` options for `up`, `logs`, `pull`, and `down`. For example, this starts PostgreSQL
with local S3 storage:

~~~sh
docker compose -f compose.yaml -f deploy/compose/postgres.yaml -f deploy/compose/s3.yaml \
  up --build -d --wait
~~~

`docker compose down` stops the selected stack and keeps its volumes. `docker compose down --volumes`
removes the stack's database and object data.

## Common operations

| Task | Command |
| --- | --- |
| Follow the selected stack | `docker compose ... logs -f` |
| Check container health | `docker compose ... ps` |
| Stop without removing data | `docker compose ... down` |
| Pull published images | `docker compose ... pull` |
| Start pulled images | `docker compose ... up -d --no-build --wait` |

Use one active backend for every stack. The frontend receives the read token, never the bootstrap
administrator token.

See [Container images](Container-images) for version pairs, [Storage and backups](Storage-and-backups)
before changing data, and [Deployment and upgrades](Deployment-and-upgrades) before an update.
