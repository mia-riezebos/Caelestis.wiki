# Connect to a server

Connect a server when you want its shared templates, progress, painters, or claims. Local templates
stay in the browser either way.

## Add the server

1. Open the Caelestis panel in Wplace, then open **Settings**.

   ![Caelestis Settings with the Servers section open.](images/settings/server-connection.png)

2. Enter the server's site origin and click **Add**. For a standard deployment, use its browser URL.
   Caelestis adds `/backend` itself. Use the full endpoint only when the server owner gives you one.

   ![The server address field and Add button in Caelestis Settings.](images/settings/server-connection.png)

3. Expand the server entry. Paste your access token if it needs one, then click **Update**.

   ![The access-token field and Update button in Caelestis Settings.](images/settings/server-connection.png)

4. Check the server group in the template panel. Its shared templates appear separately from local
   templates.

   ![Local and server template groups in the Caelestis panel.](images/overview/templates-and-overlay.png)

## Choose the right token

A server owner creates tokens in the same Settings screen. Choose **Read** for the dashboard or
viewing shared work. Choose **Report** for normal painting, tile sharing, presence, and claims.

![The token label, scope picker, and Create button in Caelestis Settings.](images/settings/access-tokens.png)

See [Authentication and tokens](Authentication-and-tokens) for the full scope list.
