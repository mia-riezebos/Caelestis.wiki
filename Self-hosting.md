# Self-hosting

Run a Caelestis server for shared templates, shared progress, and a dashboard. Docker Compose is the
supported starting point.

For a first local server, use [Run with Docker](Run-with-Docker). For a Cloudflare deployment, use
[Deploy on Cloudflare](Deploy-on-Cloudflare). This page covers storage choices and production setups.

## Choose the storage pair

| Data | Cloudflare deployment | Self-hosted deployment |
| --- | --- | --- |
| Relational records | D1 | SQLite, PostgreSQL including CNPG, or MariaDB 11.8 |
| Artwork, tile blobs, and social images | R2 | Filesystem or S3-compatible storage |
| Live state, counters, and jobs | Durable Objects | Persistent coordinator tables in the selected database |

Use one active backend replica. PostgreSQL can still use CNPG replicas and failover. The application
must connect to the writable primary and keep its ownership lock there.

## Start with Docker Compose

From a checkout of the repository:

~~~sh
cp .env.example .env
docker compose up --build -d --wait
~~~

Edit **.env** before starting. Set different private values for **ADMIN_TOKEN** and
**CAELESTIS_READ_TOKEN**, then set the current **SEASON**. Generate each token separately with:

~~~sh
openssl rand -hex 32
~~~

Compose stores SQLite data in its **data** volume and application objects in its **objects** volume.
It binds the dashboard to http://localhost:3000. Connect the userscript to
http://localhost:3000/backend with a token from this server.

Use **docker compose down** to stop the stack without deleting data. The **--volumes** option removes
the database and object volumes. Do not run it unless you intend to erase the server.

## Connect a userscript

After Compose is healthy, add `http://localhost:3000/backend` in the userscript's **Settings**. Use
an active token from this server when it asks for one.

![The server connection section in userscript Settings.](images/settings/server-connection.png)

## Choose a production setup

- Keep the default SQLite and filesystem pair for one small server on reliable local storage.
- Use PostgreSQL or CNPG for managed database failover. Use a direct connection or session pooling,
  not transaction pooling, because the backend holds an ownership lock.
- Use MariaDB 11.8 when that is the database you operate. Connect to one writable primary.
- Use generic S3 storage when you need object storage outside the server filesystem.
- Put an HTTPS reverse proxy in front of a remote server. Forward WebSocket upgrades and allow
  long-lived connections.

The frontend and backend are separate containers. The frontend never receives the bootstrap
administrator credential.

## Kubernetes

The Helm chart starts from the checked-in examples for CNPG plus S3 or MariaDB plus S3. It creates the
application pods, Service, optional Ingress, and optional PVC. It does not create a database, bucket,
or secret manager.

Start with the [CNPG and S3 example](https://github.com/mia-riezebos/Caelestis/blob/main/deploy/helm/cnpg-s3.example.yaml)
or the [MariaDB and S3 example](https://github.com/mia-riezebos/Caelestis/blob/main/deploy/helm/mariadb-s3.example.yaml).
Store credentials in Kubernetes Secrets or an external secret manager, not Helm values.

## Next steps

- [Authentication and tokens](Authentication-and-tokens)
- [Deployment and upgrades](Deployment-and-upgrades)
- [Storage and backups](Storage-and-backups)
- [Troubleshooting](Troubleshooting)
- [Complete self-hosting reference](https://github.com/mia-riezebos/Caelestis/blob/main/docs/self-hosting.md)
