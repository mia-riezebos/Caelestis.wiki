# Deployment and upgrades

Run the same tested backend and frontend version pair together. Server releases publish image digests,
migration checksums, a Helm chart, app versions, the source commit, and SHA256SUMS.

## Docker Compose updates

Before an upgrade:

1. Stop writes and take a consistent database and object backup.
2. Set the new image references in **.env**.
3. Pull and start the new containers with the same environment and volumes.

~~~sh
docker compose pull
docker compose up -d --no-build --wait
~~~

The backend takes ownership before it applies migrations or accepts traffic. Keep only one backend
active while this happens.

## Helm updates

Pin the chart version and image tags. For a planned schema change, run the migration phase with all
application replicas stopped:

~~~sh
helm upgrade caelestis CHART --version CHART_VERSION -f my-values.yaml \
  --set replicaCount=0,migration.enabled=true --wait --wait-for-jobs --timeout 15m
helm upgrade caelestis CHART --version CHART_VERSION -f my-values.yaml \
  --set replicaCount=1,migration.enabled=false --wait --timeout 10m
~~~

The migration Job uses the same image, storage, credentials, and ownership checks as the application.

## Roll back safely

Migrations have no automatic down direction. A Helm rollback changes the application image but does
not reverse database changes. Roll back by restoring the database and matching object backup you took
before the upgrade, then start the previous pinned image.

For SQLite and filesystem storage, stop the application before copying data. For PostgreSQL and S3,
back up both while writes are stopped. A database-only backup does not restore the application objects.

## Verify after deployment

- Open the dashboard and confirm its readiness endpoint is healthy.
- Connect one userscript with a read or report token.
- Check that a template, shared progress, and WebSocket updates load.
- Keep the backup until the upgrade has been observed under normal use.

![A dashboard home page after a server has loaded templates and progress.](images/dashboard/home.png)

The [stack testing reference](https://github.com/mia-riezebos/Caelestis/blob/main/docs/stack-testing.md)
describes the release matrix and upgrade checks.

See [Container images](Container-images) for Compose image pairs and registry references.
