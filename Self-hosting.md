# Self-hosting

Run a Caelestis server for shared templates, shared progress, and a dashboard. Docker Compose is the
supported starting point. The stack reference pages keep each database and storage choice separate.

For a first local server, use [Run with Docker](Run-with-Docker). For a Cloudflare deployment, use
[Deploy on Cloudflare](Deploy-on-Cloudflare).

## Choose a deployment

| Deployment | Use it when | Start here |
| --- | --- | --- |
| Docker Compose default | One small server uses local SQLite and filesystem objects. | [Run with Docker](Run-with-Docker) |
| Docker Compose plus PostgreSQL | PostgreSQL runs beside the application. | [PostgreSQL Docker stack](Docker-Compose-with-PostgreSQL) |
| Docker Compose plus MariaDB | MariaDB 11.8 runs beside the application. | [MariaDB Docker stack](Docker-Compose-with-MariaDB) |
| Docker Compose plus MinIO or external S3 | Objects should not live on the Docker host. | [S3 object storage](S3-object-storage) |
| Docker Compose plus existing CNPG | CNPG runs elsewhere and the app runs in Docker. | [CNPG Docker stack](Docker-Compose-with-CNPG) |
| Kubernetes | The application, database, and storage run in or beside a cluster. | [Kubernetes with Helm](Kubernetes-with-Helm) |

See [Docker Compose stacks](Docker-Compose-stacks) for the exact Compose-file combinations and
common commands. See [Container images](Container-images) when you run a published release instead
of building locally.

## Choose the storage pair

| Data | Cloudflare deployment | Self-hosted deployment |
| --- | --- | --- |
| Relational records | D1 | SQLite, PostgreSQL including CNPG, or MariaDB 11.8 |
| Artwork, tile blobs, and social images | R2 | Filesystem or S3-compatible storage |
| Live state, counters, and jobs | Durable Objects | Persistent coordinator tables in the selected database |

Use one active backend replica. PostgreSQL can still use CNPG replicas and failover. The application
must connect to the writable primary and keep its ownership lock there.

## Connect a userscript

After Compose is healthy, add `http://localhost:3000/backend` in the userscript's **Settings**. Use
an active token from this server when it asks for one.

![The server connection section in userscript Settings.](images/settings/server-connection.png)

## Shared rules

Use one active backend replica. PostgreSQL can still use CNPG replicas and failover, but the
application connects to the writable primary and keeps its ownership lock there. Use a direct
connection or session pooling, not transaction pooling.

Keep the frontend and backend separate. The frontend receives the read token, never the bootstrap
administrator token. Put an HTTPS reverse proxy in front of a remote server. Forward WebSocket
upgrades and allow long-lived connections.

## Next steps

- [Authentication and tokens](Authentication-and-tokens)
- [Docker Compose stacks](Docker-Compose-stacks)
- [Kubernetes with Helm](Kubernetes-with-Helm)
- [Deployment and upgrades](Deployment-and-upgrades)
- [Storage and backups](Storage-and-backups)
- [Troubleshooting](Troubleshooting)
- [Complete self-hosting reference](https://github.com/mia-riezebos/Caelestis/blob/main/docs/self-hosting.md)
