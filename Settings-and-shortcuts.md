# Settings and shortcuts

Open **Settings** from the Caelestis panel. Settings stay in the browser that owns the userscript.
Server tokens stay with their matching server connection.

## Servers

Add a server URL, then enter or update its access token. Caelestis shows whether the server is
connected, needs a token, or cannot be reached. Disconnecting removes the local connection.

An administrator token also exposes access-token management for that server. Create a labelled
**read**, **report**, or **admin** token for a person or service, and revoke a token that should no
longer work. The bootstrap administrator token stays in the server environment and never appears
here.

![The server connection section in Settings.](images/settings/server-connection.png)

![An administrator server connection with access-token controls.](images/settings/access-tokens.png)

## Painting

**Middle-click colour order** chooses whether colour navigation visits unpainted pixels first or
mismatches first. It works inside the template at the viewport centre, then uses the nearest template
when the centre is empty.

## Notifications

These toast choices affect messages inside Wplace:

| Setting | What it controls |
| --- | --- |
| Template regressions | A template loses progress. |
| Sustained griefing | Damage to a template continues. |
| Userscript updates | A newer Caelestis version is available. |
| Action feedback | Routine progress and success messages. Errors and action warnings still appear. |

## Contribution and painters

| Setting | What it shares or shows |
| --- | --- |
| Report my activity | Paint activity only where server templates cover the map, sent only to their server. |
| Share tiles | Fetched tiles under the same coverage and server rule. |
| Share where I am | Your viewport and drafts while this browser tab is open. Nothing is stored for later. |
| Show other painters | The master switch for people and claims on the map. |
| Show painters' viewports | Where painters are looking and their drafted pixels. |
| Show region claims | Your claims and other painters' claims. Your own fill moves aside under the pointer. |

![Contribution, presence, and claim-sharing controls in Settings.](images/settings/sharing.png)

## Keyboard shortcuts

Select a key control to record a new binding. Press Escape to keep the old key. Moving a key to one
action removes it from the action that used it before. **Reset** restores the defaults.

You can rebind these actions:

- Previous and next unfinished colour.
- Open or commit a paint draft, cancel it, jump to a selected colour, peek at the map, undo, and redo.
- Open the panel, toggle Wplace theme, open claim mode, and show or hide other painters and claims.
- Toggle contrast rings, selected-colour-only display, template display controls, visibility, mismatch
  markers, and selected-colour markers.
- Set overlay opacity to 20%, 40%, 60%, 80%, or 100%.
- Open the keyboard shortcut reference.

![Shortcut rebinding controls in Settings.](images/settings/rebinding.png)

![The shortcut reference for the current bindings.](images/settings/shortcut-reference.png)

## Diagnostics

**Debug logging** adds detailed console output for a bug report. **Performance profiling** measures
Caelestis CPU, GPU, and known buffers. It adds a small cost while it is running. You can reset or
copy the resulting profile from Settings.

![The debug logging and performance profiling controls.](images/settings/diagnostics.png)
