# Overlay and painting

The overlay makes a template readable over Wplace without converting it into a second image. Tune it
for the map you are looking at, then use it to find real paint work.

## Make the overlay readable

Each template can have its own appearance. The appearance panel controls:

- Pixel size and rounding, including small-pixel, full-pixel, and corner-pixel styles.
- Position, rotation, and opacity.
- Contrast rings around pixels that need more separation from the map.
- Which palette colours are visible.
- Mismatch, unpainted, and selected-colour markers, with their size and colour.
- Dimming of other visible templates while you work on one.

The map rail also gives you quick controls for the focused template. Use the template display menu
when you need a compact view of its appearance or lifecycle controls.

## Pick a colour and find its work

Choose a colour in Wplace. Caelestis shows its remaining work in the palette and can fly to the
nearest unfinished pixel for that colour. You can cycle unfinished colours, open or commit a paint
draft, cancel it, and hold a key to peek at the unmodified map.

Pick source colours from the template when you need to see what the artwork asks for. Source picking
also works when the visible overlay pixels do not fill their source cell. Middle-click colour
navigation follows the order chosen in Settings: unpainted pixels first or mismatches first.

## Mark what needs attention

Caelestis can mark three different things:

- **Mismatches** are painted pixels with the wrong target colour.
- **Unpainted pixels** are target pixels the server has not observed as correct.
- **Selected-colour markers** show the unfinished work for the Wplace colour you chose.

Markers are a guide, not a replacement for Wplace's own paint confirmation. Server data can arrive
after the map changes. If something looks stale, see [Troubleshooting](Troubleshooting).

## Shortcuts

Open the keyboard reference from the rail to see the current keys. Every listed action can be
rebound in [Settings and shortcuts](Settings-and-shortcuts). The reference always shows the bindings
you have now, not a hard-coded keyboard layout.
