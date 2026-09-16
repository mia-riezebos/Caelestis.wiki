# Connect to a server

Connect a server when you want its shared templates, progress, painters, or claims. Local templates
stay in the browser either way.

## Add the server

1. Open the Caelestis panel in Wplace. Click the **Settings** gear, outlined below.

   ![The Settings gear outlined in orange in the Caelestis panel header.](images/settings/connection-open-settings.png)

2. Enter the server's site origin and click **Add**. For a standard deployment, use its browser URL.
   Caelestis adds `/backend` itself. Use the full endpoint only when the server owner gives you one.

   The example below uses `https://caelestis.mia.cx`. Enter the address your server owner gives you.

   ![A server address entered beside the Add button, with both outlined in orange.](images/settings/connection-add-address.png)

3. Find the new server below the address field. If its controls are hidden, click its name to expand it.

   ![The collapsed Caelestis server row outlined in orange, with its arrow and token status visible.](images/settings/connection-expand-server.png)

4. If the server asks for a token, paste yours into **Access token** and click **Connect**.
   Ask the server owner for a token if you don't have one. The screenshot uses a dummy token.
   An already connected server shows **Update** instead.

   ![The expanded server with a masked token and Connect button outlined in orange.](images/settings/connection-enter-token.png)

After connecting, use the back arrow beside **Settings** to return to your templates.
The server's shared templates appear in their own group, separately from **Local**.

## Choose the right token

A server owner creates tokens in the same Settings screen. Choose **Read** for the dashboard or
viewing shared work. Choose **Report** for normal painting, tile sharing, presence, and claims.

![The token label, scope picker, and Create button in Caelestis Settings.](images/settings/access-tokens.png)

See [Authentication and tokens](Authentication-and-tokens) for the full scope list.
