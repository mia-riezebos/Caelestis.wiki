# Container images

Each server release publishes matching backend and frontend images for `linux/amd64` and `linux/arm64`.
Use the pair listed on one release. Do not mix a backend from one release with a frontend from another.

## Registries

| Registry | Backend | Frontend |
| --- | --- | --- |
| Docker Hub | `miacx/caelestis-backend` | `miacx/caelestis-frontend` |
| GitHub Container Registry | `ghcr.io/mia-riezebos/caelestis-backend` | `ghcr.io/mia-riezebos/caelestis-frontend` |

The release assets list the tested image references, digests, versions, and checksums. Patch tags are
immutable. Use a matching release pair when you pin a production deployment.

## Use published images with Compose

Put the two matching image references in `.env`.

~~~dotenv
CAELESTIS_BACKEND_IMAGE=miacx/caelestis-backend:YOUR_BACKEND_TAG
CAELESTIS_FRONTEND_IMAGE=miacx/caelestis-frontend:YOUR_FRONTEND_TAG
~~~

Then use the normal stack files without building from the checkout.

~~~sh
docker compose -f compose.yaml pull
docker compose -f compose.yaml up -d --no-build --wait
~~~

Include the same extra `-f` files when your stack uses PostgreSQL, MariaDB, S3, or CNPG.

## Runtime variants

Backend releases can include explicit `-node` and `-bun` variants. Select a suffix only when you
mean to choose that runtime. The dashboard uses its matching frontend image.

## Update safely

Take a consistent database and object backup first. Pull the new matching pair, start it with the
same stack files and volumes, then check the dashboard and one userscript connection. See
[Deployment and upgrades](Deployment-and-upgrades) for the migration sequence.
