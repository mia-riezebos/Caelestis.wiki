# Getting started

Use a local template without a server. Connect a server when you need shared templates or progress.

## Install the userscript

1. Install a userscript manager, such as [Violentmonkey](https://violentmonkey.github.io/).
2. Open the [stable Caelestis installer](https://github.com/mia-riezebos/Caelestis/releases/latest/download/caelestis.user.js).
3. Let the manager install the script, then open [Wplace](https://wplace.live).

Caelestis adds controls beside Wplace's map controls. Open its panel for the template library and
settings.

## Place a template

1. Import a PNG, Blue Marble export, or native `.wplace` file.
2. Put the template at the part of the map you want to paint.
3. Adjust the overlay until its pixels line up with the map.
4. Pick a Wplace colour. Use the template palette or shortcut reference to find remaining pixels.

Start in the Local section of the template tree. Hover **Import a template** and choose the file to
add.

![The Local template tree with the Import a template action hovered.](images/getting-started/import-template.png)

After import, Caelestis enters placement. Move the artwork, then use the blue check to keep it or
the × to cancel it.

![An imported template in placement, with its check and cancel controls beside the map.](images/getting-started/placement-controls.png)

The [template guide](Templates) covers formats, placement, organisation, and exports. The
[overlay and painting guide](Overlay-and-painting) covers the controls you will use while painting.

![The template tree beside a placed overlay, with the import action visible.](images/overview/templates-and-overlay.png)

![The Wplace colour palette with Caelestis remaining-work markers on the map.](images/painting/colour-work.png)

## Connect a server

Open **Settings** in the Caelestis panel. Add the server address and enter an access token if the
server requires one. The userscript normally adds `/backend` when you give it a site origin. A
server owner can give you the complete endpoint instead.

Shared templates appear beside local templates. The server provides progress, contributions,
timelapses, painters, and region claims. Local templates stay in the browser.

![The Caelestis server connection section in Settings.](images/settings/server-connection.png)

## Open the dashboard

The official dashboard is at [caelestis.mia.cx](https://caelestis.mia.cx). For another server, open
its dashboard URL and use the same read token as the userscript when it asks. The
[dashboard guide](Dashboard) explains its folder, template, progress, and timelapse views.

## If the install did not work

Confirm that the userscript manager lists Caelestis as enabled. Reload Wplace after installing or
updating it. If the panel still does not appear, start with [Troubleshooting](Troubleshooting).
