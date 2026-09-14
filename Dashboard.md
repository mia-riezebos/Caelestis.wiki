# Dashboard

The dashboard is the browser view of a Caelestis server. It shows server templates and their shared
history. Local-only templates do not appear there.

## Connect to a server

The official dashboard is [caelestis.mia.cx](https://caelestis.mia.cx). A private dashboard asks for
the server URL and a token with read access. Use the same token you use in the userscript unless the
server owner gave you a different read token.

![The dashboard home page with folders, templates, and progress.](images/dashboard/home.png)

## Browse the project

The home page groups templates by folder. A folder page shows its own progress, colour breakdown,
statistics, and child templates. A template page includes a link back to its position on Wplace.

![A template page with its image, progress meter, and map view.](images/dashboard/template.png)

## Understand the charts

Dashboard statistics include progress, contribution totals, leaderboards, pace, and a contribution
heatmap. Pace estimates depend on the selected history window and the data the server retained. A
gap in observations stays a gap. Caelestis does not invent activity where it has no scan or report.

You can choose the people and pace windows shown in the chart. The dashboard streams supported live
updates, but a server may still need time to observe newly changed canvas tiles.

![The pace chart for a server template.](images/dashboard/pace.png)

![The contribution heatmap and progress-by-colour list.](images/dashboard/colour-progress.png)

## Play a timelapse

Open a template page to play its recorded tile history. Scrub through the timeline, change playback
speed, and return to live state. A frozen template ends at its chosen timelapse point. Missing
history stays missing instead of being filled with guessed frames.

If a dashboard view cannot load, check the server address and token first. Then use
[Troubleshooting](Troubleshooting).

![The template timelapse controls.](images/dashboard/timelapse.png)
