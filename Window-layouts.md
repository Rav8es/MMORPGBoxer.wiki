## The Layouts window
Open it with **Layouts...** in the control panel, the **Layout** button on the toolbar, or the tray menu. Every layout is listed on the left. Click one to see:
- a **picture** of where each of your slots goes, labelled with its names,
- an **explanation** of the layout and what it's good for,
- each slot's **size** in pixels, and any slot the layout has no place for.

**Use This Layout** (or double-click) switches to it; running clients move straight away. **Save Current Positions...** saves where your windows are now as a new layout, and **Delete Layout** removes one you saved (the built-in ones can't be deleted). **Ctrl+Alt+S** still steps to the next layout without opening the window.

## Grid (recommended)
With `Columns=2`, `Width=1920` and `Height=1080`, a 2×2 grid fills a 4K screen exactly:
```
+-----------+-----------+
|  Slot 1   |  Slot 2   |
| 0,0       | 1920,0    |
+-----------+-----------+
|  Slot 3   |  Slot 4   |
| 0,1080    | 1920,1080 |
+-----------+-----------+
```
Each client runs at its real 1920×1080 resolution, so nothing is stretched and the mouse lines up.

## Resolution per slot
Each slot can have its own game resolution. EverQuest draws at exactly the size of its window, so a slot's resolution is its window size.

- **Control panel:** click a slot, pick its **Resolution**, and click **Save**.
- **Setup Wizard:** use the **Resolution** column on the *Characters & accounts* page. The layout preview on the next page shows the result.
- **Choices:** **Fill slot** (default) uses the slot's whole space in the layout. You can also pick a common size like 1920x1080, 2560x1440, 3440x1440 or 1280x720, or **Custom...** to type any size, e.g. 2200x1000.
- **Placement:** a slot with its own resolution is **centred in its slot's space**, and kept on screen if it's bigger.
- **Running clients change straight away.** The app resizes the window and tells EverQuest to redraw at the new size.
- Stored in `[Resolutions]` in MMORPGBoxer.ini as `slot=WidthxHeight` (empty = fill slot).

## Taskbar
With `UseWorkArea=1` (the default), every layout fits in the area **above the taskbar**, so the bottom row is never hidden behind it. The windows are then slightly shorter than the full screen. For example, with a 72-pixel taskbar a 2×2 grid uses 1920×1044 windows. **Restart your clients** after changing this, so EverQuest starts at the new size.

To use the full screen height instead, set `UseWorkArea=0` and turn on **Automatically hide the taskbar** (Windows Settings → Personalization → Taskbar → Taskbar behaviors).

## Layout presets
Pick a layout in the [Layouts window](#the-layouts-window), or press **Ctrl+Alt+S** to step through them. Built-in presets scale to any monitor. Sizes below are for 4K:

| Preset | Slots |
|---|---|
| **Top + 2 Bottom** | 1 = whole top half (3840×1080) · 2, 3 = bottom halves (1920×1080). See the note below. |
| **Top Center + 2 Bottom** | 1 = 1920×1080 centered on top · 2, 3 = bottom halves. Every window is 1080p, so it's the most reliable. |
| **Top + 3 Bottom** | 1 = whole top half · 2, 3, 4 = bottom thirds (1280×1080) |
| **Left + 2 Right** | 1 = whole left half (1920×2160) · 2, 3 = right quarters |
| **Big + 3 Right** | 1 = 2880×1620 top-left · 2, 3, 4 = 960×540 down the right |
| **Big + 4 Bottom** | 1 = 3840×1620 across the top · 2–5 = 960×540 along the bottom |
| **Side by Side** | 1, 2 = left and right halves |
| **Top / Bottom** | 1, 2 = top and bottom halves |

```
+-----------------------+        Top + 2 Bottom
|        Slot 1         |
+-----------+-----------+
|  Slot 2   |  Slot 3   |
+-----------+-----------+
```

Slots that a layout has no place for are left where they are.

**Note on full-width slots:** EverQuest starts every client with a title bar and border around the picture. A slot as wide as the whole monitor wouldn't fit on screen with that border, so Windows would squeeze it, and the picture would end up smaller than the slot with black space around it. The app therefore makes any slot that's too big for that slightly smaller and centres it. On a 4K screen, a full-width slot is 3808 wide with a 16-pixel gap at each side. After changing layout, close and relaunch your clients so they start at the right size.

**Important (EverQuest): restart the clients after changing layout.** EverQuest picks its drawing size and mouse position when it starts. Before each client launches, the app writes that slot's size and position for the chosen layout into eqclient.ini. Clients that were already running get moved and stretched, and their mouse may be off until they're restarted.

## Your own layouts
- **Easiest:** turn borders on (Ctrl+Alt+U), drag and size each client where you want it, then click **Save Current Positions...** in the Layouts window (or **Save Layout...** in the control panel) and give it a name. It's added to the list and saved in MMORPGBoxer.ini.
- **By hand:** add a section to MMORPGBoxer.ini (pixels from the monitor's top-left, as `x,y,width,height`):
  ```
  [Layout.My Layout]
  1=0,0,3840,1080
  2=0,1080,1920,1080
  3=1920,1080,1920,1080
  ```

## Swap
The active client sits in a large **main** region (2880×1620 by default) and the others go in small 960×540 regions around it. Pressing a client's hotkey or clicking it moves it into the main region.

**Limitation:** EverQuest stretches instead of redrawing when its window is resized, and moving a client after it starts breaks the mouse. Swap therefore looks and behaves worse than Grid with EverQuest. The regions are defined in `[SwapLayout]`.

## Borders
`HideBorders=1` hides title bars and borders so clients sit edge to edge. **Ctrl+Alt+U** shows them again until the next Arrange (**Ctrl+Alt+G**).

By default (`BorderMode=Clip`) the app doesn't remove EverQuest's title bar. EverQuest keeps putting it back, which squashes its picture. Instead, the app places each window so its **picture** sits exactly on the slot, and tells Windows to show only the picture area. The title bar and border still exist for EverQuest, but they're invisible, can't be clicked, and don't cover neighbouring windows. On Windows 10 and 11 the title bar is normally drawn by the Desktop Window Manager on top of the window, where a clip can't reach it, so the app also tells Windows not to draw each client's frame that way. If Windows refuses for a client, the app removes that client's title bar instead. `BorderMode=Strip` goes back to removing the title bar for every client.

## Active client highlight
A red frame is drawn around the client you're playing in, so you always know which slot has the keyboard. It's click-through, so it never blocks the game. Set it in `[Highlight]`:
```
[Highlight]
Enabled=1
; RRGGBB hex colour
Color=FF0000
; pixels
Thickness=4
```

---
← [Slots and launching](Slots-and-launching) · [Home](Home) · [Broadcasting (how it works)](Broadcasting) →
