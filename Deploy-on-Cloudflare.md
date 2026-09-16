# Deploy on Cloudflare

This deploys the Caelestis backend and dashboard as two Cloudflare Workers. Start from a fork. The
checked-in `wrangler.toml` files belong to the official deployment. The self-hosted examples use
your own names and `workers.dev`, so a custom domain is not required.

## Deploy the backend and dashboard

1. Fork [Caelestis](https://github.com/mia-riezebos/Caelestis), then work from your fork.

   ![The GitHub Fork button on the Caelestis repository.](images/install/github-fork.png)

2. Clone your fork, install dependencies, and build the apps.

   ~~~sh
   git clone https://github.com/YOUR_ACCOUNT/Caelestis.git
   cd Caelestis
   pnpm install
   pnpm build
   ~~~

   ![The GitHub Code menu with the HTTPS clone address.](images/install/github-clone.png)

3. Sign in to the Cloudflare account that will own the Workers, D1 database, and R2 bucket.

   ~~~sh
   pnpm exec wrangler login
   ~~~

   ![Cloudflare's Wrangler login command reference.](images/install/cloudflare-login.png)

4. Create a D1 database and R2 bucket. Pick names that are unique in your Cloudflare account.

   ~~~sh
   pnpm exec wrangler d1 create caelestis-YOUR_NAME
   pnpm exec wrangler r2 bucket create caelestis-YOUR_NAME-blobs
   ~~~

   Copy the D1 database ID from the first command. You will add it to the backend configuration.

   ![Cloudflare's D1 create command reference.](images/install/cloudflare-d1.png)

   ![Cloudflare's R2 bucket create command reference.](images/install/cloudflare-r2.png)

5. Copy the self-hosted Worker configurations. Replace the example Worker, database, and bucket
   names. Put the D1 ID into `database_id`. Use the same backend Worker and R2 bucket names in the
   frontend file. Generate a UUIDv7 for `SERVER_ID` and replace the example value.

   ~~~sh
   cp apps/backend/wrangler.self-hosted.example.toml apps/backend/wrangler.self-hosted.toml
   cp apps/frontend/wrangler.self-hosted.example.toml apps/frontend/wrangler.self-hosted.toml
   npx --yes uuid@latest v7
   ~~~

   ![The backend self-hosted Wrangler configuration with D1 and R2 bindings.](images/install/cloudflare-backend-config.png)

   ![The frontend self-hosted Wrangler configuration with the backend service binding.](images/install/cloudflare-frontend-config.png)

6. Set the backend administrator secret, apply its D1 migrations, then deploy the backend. Wrangler
   prompts for the secret and prints the new Worker URL.

   ~~~sh
   pnpm --dir apps/backend exec wrangler secret put ADMIN_TOKEN --config wrangler.self-hosted.toml
   pnpm --dir apps/backend exec wrangler d1 migrations apply DB --remote --config wrangler.self-hosted.toml
   pnpm --dir apps/backend exec wrangler deploy --config wrangler.self-hosted.toml
   ~~~

   Keep the administrator secret somewhere private. You need it once to create the dashboard token.

   ![The backend configuration with its Worker, D1, and R2 bindings.](images/install/cloudflare-backend-config.png)

7. Create a read token for the dashboard. Follow [Install the userscript](Install-the-userscript) if
   needed. In its Settings, add the backend Worker's `workers.dev` origin, paste `ADMIN_TOKEN`, and
   create a **Read** token named `Dashboard`. Copy the one-time value. Disconnect that bootstrap
   entry when you are done.

   ![The access-token controls, with the Read scope and Create button visible.](images/settings/access-tokens.png)

8. Store that read token as the frontend secret, then deploy the frontend. The frontend deployment
   comes second because it binds directly to the backend Worker.

   ~~~sh
   pnpm --dir apps/frontend exec wrangler secret put CAELESTIS_READ_TOKEN --config wrangler.self-hosted.toml
   pnpm --dir apps/frontend exec wrangler deploy --config wrangler.self-hosted.toml
   ~~~

   ![The frontend configuration using the backend Worker service binding.](images/install/cloudflare-frontend-config.png)

9. Open the frontend `workers.dev` URL printed by Wrangler. It is your dashboard URL.

   ![A Caelestis dashboard with server folders and template progress.](images/dashboard/home.png)

## Optional: connect the userscript

1. In Wplace, open Caelestis **Settings** and add the backend Worker's `workers.dev` origin. Do not
   add `/backend` yourself unless you are using a complete endpoint from a server owner.

   ![An example workers.dev address entered beside the Add button, with both outlined in orange.](images/settings/connection-add-worker-address.png)

2. Expand the new entry if needed, paste a read or report token, and click **Connect**.
   An already connected server shows **Update** instead.

   ![A masked example token beside the Connect button, with both outlined in orange.](images/settings/connection-enter-token.png)

3. Open the panel again. Server templates appear under the server name beside your local templates.

   ![Local and server template groups in the Caelestis panel.](images/overview/templates-and-overlay.png)

See [Authentication and tokens](Authentication-and-tokens) before sharing tokens with other people.
