# Templates

Each template has a source image, a position on Wplace, and organisation metadata. Local templates
stay in this browser. Server templates are available to people connected to that server.

![A placed template beside the Caelestis template tree.](images/overview/templates-and-overlay.png)

## Import and export

Import PNG images, Blue Marble exports, and native `.wplace` files. Use the normal placement flow
to put a template on the map. You can export a placed template as a native `.wplace` file when you
need to take it back to Wplace.

![The Local template tree with the Import a template action hovered.](images/getting-started/import-template.png)

For an existing template, use its menu to move it, duplicate it, change its source, or remove it.
**Use canvas artwork** captures the committed Wplace artwork as the new source. It is available for
local templates and for server templates when your token has administrator access. Treat it as an
intentional source change, not an undo button.

## Place and adjust artwork

Place a template where the artwork belongs, then use the overlay controls to fine-tune its position,
rotation, pixel size, rounding, opacity, and visible colours. Those controls never rewrite the
original file. Read [Overlay and painting](Overlay-and-painting) for the visual controls.

![An imported template in placement, with its check and cancel controls beside the map.](images/getting-started/placement-controls.png)

![The display menu for a placed template.](images/overlay/template-display-menu.png)

## Organise templates

- Create nested folders and drag rows to the order that makes sense to the group.
- Rename folders and templates in place.
- Move local templates between folders or upload them to a server you administer.
- Add reusable tags to local or server folders and templates.
- Search by name, then combine it with filters for source, visibility, lifecycle, alarms, claims,
  and tags.
- Sort the same library a different way when you need to inspect progress or new work.

The normal view is a tree. The panel popout also has a preview grid with artwork cards and a separate
progress pane. Switching views changes no template data.

![The template sort menu.](images/templates/sort-and-filter.png)

## Native Wplace templates

Caelestis reads Wplace personal templates and preserves their folders, appearance, and artwork
history. It also works with Wplace alliance templates. Local and server stores remain separate from
those native stores. An alliance can therefore use Caelestis storage without inheriting Wplace's
native storage limits.

## Template states

Server templates can show progress, a finished state, a frozen timelapse, or a regression warning.
Finished and frozen mean different things. Finishing stops ordinary work. Freezing keeps the
timelapse at a deliberate endpoint. A warning marks a sustained loss of correct pixels, not every
ordinary mismatch.

Use [Progress and collaboration](Progress-and-collaboration) for what those states mean to painters
and administrators.
