# Progress and collaboration

Server templates record which pixels are correct, missing, or mismatched. Local templates can guide
painting, but they do not create a shared progress record.

## Read progress

Open progress on a template, folder, or server to see completed, unpainted, and mismatched pixels.
The colour breakdown shows where a particular Wplace colour still has work. Sort it by palette,
name, completion, pixels left, mismatches, unpainted pixels, or size.

The server remains the shared source of truth. Caelestis keeps local counters responsive while
reports and tile observations settle. Coverage can be incomplete while the server waits for a tile
scan, so a percentage is not proof that every source pixel has been checked.

![A server template page with its progress meter and map view.](images/dashboard/template.png)

## Finished, frozen, and regression states

- **Finished** means the template is marked complete.
- **Timelapse frozen** keeps the historical playback at a chosen endpoint.
- **Regression or grief warning** means a sustained loss of correct pixels. It does not fire for one
  ordinary mismatch.

Administrators can dismiss a resolved grief alert. A later loss can create a new alert.

![Timelapse playback controls on a server template page.](images/dashboard/timelapse.png)

## Favourites are not region claims

Favourite a template when you want it in your own work drawer. It is a saved preference about what
you plan to paint. A region claim is an actual area on the map. The two are intentionally separate,
so saving a favourite never blocks a location and drawing a claim never creates a favourite.

## Work with painters

When **Share where I am** is enabled, Caelestis can show painters near your viewport. A painter may
share a browsing viewport, drafted pixels, and region claims. Hover a nearby item to read its name.
Use **Fly to** from the Painters drawer to move to someone who has shared a viewport.

The drawer lists people near the part of the map you are viewing. Its total can include other people
on the same server who are not nearby. Use the rail or Settings to hide everyone, only viewports, or
only claims.

## Draw a region claim

Open claim mode from the rail or its shortcut. It is a map editor with selection, direct selection,
lasso, pen, pencil, paintbrush, eraser, rectangle, ellipse, and hand tools. Hold or right-click a
drawer tool to choose related tools. Save writes the current set of claims. Cancel leaves the saved
claims unchanged.

Claims can overlap templates but do not require one. They route to eligible connected servers and
expire after 30 days without renewal from an authenticated owner connection. This prevents abandoned
areas becoming permanent reservations.

![The claim editor with shape tools, selection state, and Save claims control.](images/collaboration/claim-editor.png)
