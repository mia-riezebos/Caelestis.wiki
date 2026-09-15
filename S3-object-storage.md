# S3 object storage

S3 storage is independent of the database choice. Use it with SQLite, PostgreSQL, MariaDB, or CNPG
when artwork, tile blobs, and social images should live outside the application filesystem.

## Local S3 with MinIO

Add `deploy/compose/s3.yaml` to any Compose database stack. It starts MinIO and creates a dedicated
`caelestis` bucket for that stack.

| Variable | Purpose |
| --- | --- |
| `MINIO_ROOT_PASSWORD` | Required private MinIO password. |
| `MINIO_ROOT_USER` | Optional MinIO username. Defaults to `caelestis`. |

For PostgreSQL plus MinIO:

~~~sh
docker compose -f compose.yaml -f deploy/compose/postgres.yaml -f deploy/compose/s3.yaml \
  up --build -d --wait
~~~

The S3 overlay sets the bucket, endpoint, path style, and credentials for both application
containers. Its `s3` volume contains the local MinIO data.

## Existing S3 service

Do not add `deploy/compose/s3.yaml` when you use an existing S3-compatible provider. Create a
dedicated bucket first, then set these values in `.env`.

| Variable | Purpose |
| --- | --- |
| `OBJECT_STORAGE=s3` | Select S3 instead of filesystem objects. |
| `S3_BUCKET` | Existing bucket for this one Caelestis server. |
| `S3_ENDPOINT` | Provider endpoint, including `https://` when applicable. |
| `S3_REGION` | Signing region. |
| `S3_FORCE_PATH_STYLE` | Set `true` only for providers that require path-style addresses. |
| `AWS_ACCESS_KEY_ID` | S3 credential access key. |
| `AWS_SECRET_ACCESS_KEY` | S3 credential secret. |
| `AWS_SESSION_TOKEN` | Optional temporary-credential token. |

The server does not create external buckets. Its credentials need object get, put, delete, and
bucket listing permissions. The provider must support conditional object creation.

## Back up and update

Back up the relational database and bucket from the same point in time. A database-only restore
does not restore template images or tile objects. See [Storage and backups](Storage-and-backups) and
[Deployment and upgrades](Deployment-and-upgrades).

For an application in Kubernetes, configure the same S3 values through the
[Kubernetes with Helm](Kubernetes-with-Helm) chart values and Secret.
