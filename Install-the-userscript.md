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

   ![Caelestis Settings with the Servers section open.](images/settings/server-connection.png)

2. Enter the server's site origin and click **Add**. For example, enter
   `https://templates.example.org`, not a copied API path. Caelestis normally adds `/backend`.

   ![The server address field and Add button in Caelestis Settings.](images/settings/server-connection.png)

3. Expand the new server. Paste its access token if it asks for one, then click **Update**.

   ![The server token field and Update button in Caelestis Settings.](images/settings/server-connection.png)

See [Connect to a server](Connect-to-a-server) for the same flow with more detail.

## Next

Start with [Getting started](Getting-started), then use [Templates](Templates) when you want to
import and place artwork.
