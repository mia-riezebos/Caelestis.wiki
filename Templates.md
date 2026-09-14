# Templates

Templates are the source image, its position on Wplace, and the way you organise it. A local
template stays in this browser. A server template is available to people connected to that server.

## Import and export

Import PNG images, Blue Marble exports, and native `.wplace` files. Use the normal placement flow
to put a template on the map. You can export a placed template as a native `.wplace` file when you
need to take it back to Wplace.

For an existing template, use its menu to move it, duplicate it, change its source, or remove it.
**Use canvas artwork** captures the committed Wplace artwork as the new source. It is available for
local templates and for server templates when your token has administrator access. Treat it as an
intentional source change, not an undo button.

## Place and adjust artwork

Place a template where the artwork belongs, then use the overlay controls to fine-tune its position,
rotation, pixel size, rounding, opacity, and visible colours. Those controls never rewrite the
original file. Read [Overlay and painting](Overlay-and-painting) for the visual controls.

## Keep the library useful

- Create nested folders and drag rows to the order that makes sense to the group.
- Rename folders and templates in place.
- Move local templates between folders or upload them to a server you administer.
- Add reusable tags to local or server folders and templates.
- Search by name, then combine it with filters for source, visibility, lifecycle, alarms, claims,
  and tags.
- Sort the same library a different way when you need to inspect progress or new work.

The normal view is a tree. The panel popout also has a preview grid with artwork cards and a separate
progress pane. Switching views changes no template data.

## Native Wplace templates

Caelestis recognises Wplace's personal templates and can preserve their folders, appearance, and
artwork history. It also works with Wplace alliance templates. Caelestis keeps its local and server
stores beside those native stores rather than replacing them, so an alliance does not inherit native
storage limits for all of its Caelestis work.

## Template states

Server templates can show progress, a finished state, a frozen timelapse, or a regression warning.
Finished and frozen mean different things. Finishing stops ordinary work. Freezing keeps the
timelapse at a deliberate endpoint. A warning marks a sustained loss of correct pixels, not every
ordinary mismatch.

Use [Progress and collaboration](Progress-and-collaboration) for what those states mean to painters
and administrators.
