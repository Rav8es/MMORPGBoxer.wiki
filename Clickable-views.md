*Not available for EVE Online, whose rules don't allow overlays that act in other clients.*

A **view** is a live copy of part of one client, shown anywhere on screen. **Clicking the copy clicks the real button in the source client.** This is how you use slot 2's hotbar from slot 1.

## The Clickable Views window
Open it with **Ctrl+Alt+E**, the **Edit Views** button on the toolbar, or **Clickable Views...** in the control panel. It lists every view and lets you:
- **New View...:** make a view (see [Create a view](#create-a-view)).
- **Change Area...:** pick a new area for the selected view to copy, from any client.
- **Move / Resize...:** drag a new box for where the selected view is shown, or just click to move it without changing its size.
- **Rename...** (or double-click a view), **Delete**, **Delete All...**
- **Show Where:** flashes a red box where the selected view is.
- **Copies from slot:** make the selected view copy the same area from a different client.
- **Opacity:** how see-through the selected view is.
- **Show views**, **Show views when MMORPG Boxer starts**, and **Clicking a view** (Switch, Send or Focus; see [View settings](#view-settings)).

The window hides itself while you drag boxes on screen and comes back afterwards.

## Create a view
1. Click **New View...** in the Clickable Views window, or press **Ctrl+Alt+C**. The screen dims.
2. **Step 1:** drag a red box around the area to copy, for example slot 2's hotbar.
3. **Step 2:** drag a box where the copy should appear, for example a corner of slot 1. Or just **click once** to place it at the same size.
4. The view appears immediately and is saved in `[VFX]`.

Press **Esc** at either step to cancel.

## Use it
- **Left- or right-click** a button in the view. The app switches to the source client, clicks the real button, then switches back with the mouse where it was.
- Modifier keys you hold (Shift, Ctrl, Alt) still apply to the click.

## Shortcuts and the config file
- **Ctrl+Alt+D:** delete the view under the mouse.
- **Ctrl+Alt+V:** hide or show all views.
- Each view is one line in `[VFX]` that you can edit by hand:
  ```
  View1=2|0,950,600,80|1300,950,600,80|255
  ```
  The parts are: source slot | source x,y,w,h (in a 1920×1080 client) | destination x,y,w,h (screen) | opacity 0–255.

## View settings
```
[VFX]
; 1 = show views when the app starts
StartOn=0
; Switch | Send | Focus
ClickMode=Switch
; ms to wait around the click in Switch mode
SwitchDelay=20
ReferenceWidth=1920
ReferenceHeight=1080
```
- **Switch:** hops to the client to click. This is reliable.
- **Send:** background click only. It's smoother but often ignored by EverQuest.
- **Focus:** clicking a view just switches to that client.

Views use Windows' own live-thumbnail feature and never touch the game itself. The source client must not be minimized.

---
← [Mirror mode and mouse broadcast](Mirror-mode-and-mouse-broadcast) · [Home](Home) · [Team and Performance](Team-and-Performance) →
