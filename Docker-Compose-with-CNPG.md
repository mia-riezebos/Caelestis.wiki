# CNPG Docker stack

This stack runs Caelestis in Docker and connects it to an existing CloudNativePG primary. It does
not create or manage the CNPG cluster. Use [Kubernetes with Helm](Kubernetes-with-Helm) when the
application also runs in that cluster.

## Compose files

Add the CNPG overlay. Add the S3 overlay too if application objects live in S3.

~~~sh
docker compose -f compose.yaml -f deploy/compose/cnpg.yaml \
  up --build -d --wait
~~~

## Required configuration

| Variable | Purpose |
| --- | --- |
| `PGHOST` | CNPG writable-primary hostname reachable from the Docker host. |
| `PGPORT` | PostgreSQL port. Defaults to `5432`. |
| `PGDATABASE` | Database name from the CNPG application Secret. |
| `PGUSER` | Application user from that Secret. |
| `PGPASSWORD` | Application password from that Secret. |
| `PG_TLS_CA_FILE` | Local path to the CNPG CA certificate. |

The overlay mounts the CA file read-only and uses `verify-full` TLS. The hostname must be covered by
that certificate. A cluster-only `.svc` name usually does not resolve from a Docker host.

Keep the normal `ADMIN_TOKEN`, `CAELESTIS_READ_TOKEN`, and `SEASON` values in `.env` too.

## Ownership and failover

Point `PGHOST` at the writable primary. Use a direct connection or session pooling. Transaction
pooling does not preserve the ownership lock Caelestis holds on its database connection.

Run one backend. If CNPG fails over, the backend stops after it loses that connection. Restart it
against the new writable primary.

## Object storage

Filesystem storage works with the CNPG overlay. For S3, add `deploy/compose/s3.yaml` for a local
MinIO stack, or configure an external bucket as described in [S3 object storage](S3-object-storage).

CNPG backup storage contains PostgreSQL backups. It is not the application object bucket. Keep the
database backup and Caelestis object backup as separate, matching copies.
