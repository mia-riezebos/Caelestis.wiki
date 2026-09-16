# Install the userscript

Caelestis runs in a desktop browser through a userscript manager. Install a manager first, then
install the current script from the latest GitHub release.

## Install

1. Install a userscript manager. [Violentmonkey](https://violentmonkey.github.io/) and
   [Tampermonkey](https://www.tampermonkey.net/) both work. This example uses Violentmonkey.

   ![Violentmonkey in the Chrome Web Store, with the Add to Chrome button visible.](images/install/userscript-manager.png)

2. Open [Caelestis releases](https://github.com/mia-riezebos/Caelestis/releases). Open the release
   marked **Latest**.

   ![The Caelestis release list with the latest userscript release selected.](images/install/github-latest-release.png)

3. Under **Assets**, click `caelestis.user.js`. Your userscript manager opens its install screen.
   Approve that screen.

   ![The latest release assets, including caelestis.user.js.](images/install/github-release-asset.png)

4. Open [Wplace](https://wplace.live) or reload an existing tab. Open the Caelestis panel from the
   map controls.

   ![The Caelestis panel beside the Wplace map.](images/overview/templates-and-overlay.png)

## Optional: connect a server

You can use local templates without a server. Connect one for shared templates, progress, painters,
or claims.

1. Open **Settings** in the Caelestis panel.

   ![The Settings gear outlined in orange in the Caelestis panel header.](images/settings/connection-open-settings.png)

2. Enter the server's site origin and click **Add**. For example, enter
   `https://caelestis.mia.cx`, not a copied API path. Use your server owner's address. Caelestis normally adds `/backend`.

   ![A server address entered beside the Add button, with both outlined in orange.](images/settings/connection-add-address.png)

3. Expand the new server if needed. Paste its access token if it asks for one, then click **Connect**.
   An already connected server shows **Update** instead.

   ![A masked example token beside the Connect button, with both outlined in orange.](images/settings/connection-enter-token.png)

See [Connect to a server](Connect-to-a-server) for the same flow with more detail.

## Next

Start with [Getting started](Getting-started), then use [Templates](Templates) when you want to
import and place artwork.
