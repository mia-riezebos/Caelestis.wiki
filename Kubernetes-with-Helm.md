# Kubernetes with Helm

The Helm chart runs the Caelestis backend and dashboard in one Pod, with a Service, optional Ingress,
and optional persistent volume. It does not create a database, S3 bucket, TLS certificate, or Secret.

## Choose a values file

| Stack | Start from | What it expects |
| --- | --- | --- |
| CNPG and S3 | [`cnpg-s3.example.yaml`](https://github.com/mia-riezebos/Caelestis/blob/main/deploy/helm/cnpg-s3.example.yaml) | CNPG writable-primary service, application credentials, CA, and an application S3 bucket. |
| MariaDB and S3 | [`mariadb-s3.example.yaml`](https://github.com/mia-riezebos/Caelestis/blob/main/deploy/helm/mariadb-s3.example.yaml) | MariaDB writable primary, application credentials, CA, and an application S3 bucket. |
| SQLite and filesystem | The chart defaults | A persistent volume with working POSIX locks. |

SQLite and filesystem storage require persistence. PostgreSQL or MariaDB with S3 can disable the
chart's PVC because their authoritative data lives outside the Pod.

## Create the inputs

Names come from your values file. The chart expects these Secret contents.

| Secret | Required keys |
| --- | --- |
| Server Secret | `ADMIN_TOKEN`, `CAELESTIS_READ_TOKEN` |
| CNPG application Secret | `username`, `password`, `dbname` by default |
| MariaDB application Secret | The keys named by `database.secretKeys` |
| Database CA Secret | `ca.crt` by default |
| S3 Secret | `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, and optional `AWS_SESSION_TOKEN` |

Use an application database owner that can create and migrate Caelestis tables. Do not use a
database superuser. Keep Secret values outside Helm values.

## Install

Copy an example values file, replace its example hostnames, bucket, origins, and Secret names, then
install the local chart from a checkout.

~~~sh
helm upgrade --install caelestis deploy/helm/caelestis \
  -f deploy/helm/cnpg-s3.example.yaml \
  --set image.tag=YOUR_IMAGE_TAG,frontend.image.tag=YOUR_IMAGE_TAG \
  --wait --timeout 10m
~~~

Use matching backend and frontend images from one server release. See [Container images](Container-images).

## Important parameters

| Value | Purpose |
| --- | --- |
| `server.origin` | Public HTTPS dashboard origin. |
| `database.adapter` | `sqlite`, `postgres`, or `mariadb`. |
| `database.host` | Writable database primary. |
| `database.tls.mode` | Keep `verify-full` for CNPG and remote MariaDB. |
| `storage.adapter` | `filesystem` or `s3`. |
| `storage.s3.existingSecret` | Secret holding S3 credentials. |
| `persistence.enabled` | Required for SQLite or filesystem objects. |
| `ingress` | Optional public HTTP and TLS routing. |

Run one backend replica. The chart uses a `Recreate` deployment strategy so a replacement waits for
the previous owner to exit.

## Upgrade and restore

Use the chart migration sequence in [Deployment and upgrades](Deployment-and-upgrades). A Helm
rollback does not undo database migrations. Back up the database and object bucket together before
an upgrade, then restore both if you roll back data.
