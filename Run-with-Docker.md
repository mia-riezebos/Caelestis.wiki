# Run with Docker

Docker Compose starts the Caelestis backend and dashboard together. The default setup uses SQLite
and filesystem storage in named Docker volumes. Start from a fork if you want to keep local changes.

## Start the stack

1. Install and start Docker Desktop, or install Docker Engine and the Compose plugin on Linux.

   ![The Docker Desktop download page.](images/install/docker-desktop.png)

2. Fork the repository if you want your own copy, then clone it.

   ~~~sh
   git clone https://github.com/YOUR_ACCOUNT/Caelestis.git
   cd Caelestis
   ~~~

   ![The GitHub Fork button on the Caelestis repository.](images/install/github-fork.png)

   ![The GitHub Code menu with the HTTPS clone address.](images/install/github-clone.png)

3. Copy the environment example. Set a different private value for each token, a server name, and
   the current Wplace season. Generate a token with `openssl rand -hex 32`.

   ~~~sh
   cp .env.example .env
   ~~~

   ![The .env example, including the two separate token fields and season setting.](images/install/docker-env.png)

4. Start both containers and wait for their health checks.

   ~~~sh
   docker compose up --build -d --wait
   ~~~

   ![The Caelestis Compose file with backend and frontend services.](images/install/docker-compose.png)

5. Open [http://localhost:3000](http://localhost:3000). The frontend reads the local backend through
   the Compose network.

   ![A Caelestis dashboard with server folders and template progress.](images/dashboard/home.png)

## Optional: connect the userscript

1. In Wplace, open Caelestis **Settings** and enter `http://localhost:3000` in the server field.
   Click **Add**. Caelestis adds `/backend` for this normal site origin.

   ![The localhost:3000 address entered beside the Add button, with both outlined in orange.](images/settings/connection-add-local-address.png)

2. Expand the new entry if needed, paste a read or report token, and click **Connect**.
   An already connected server shows **Update** instead.

   ![A masked example token beside the Connect button, with both outlined in orange.](images/settings/connection-enter-token.png)

3. Return to the panel. The server appears beside your local templates.

   ![Local and server template groups in the Caelestis panel.](images/overview/templates-and-overlay.png)

`docker compose down` stops the stack and keeps its data volumes. Use `docker compose down --volumes`
only when you intend to remove its database and stored objects.

For PostgreSQL, MariaDB, S3, CNPG, and Kubernetes, see [Docker Compose stacks](Docker-Compose-stacks)
and [Self-hosting](Self-hosting).
