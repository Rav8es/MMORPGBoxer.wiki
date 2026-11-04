*EverQuest only (see [Supported games](Supported-games)).*

## Mirror mode (Ctrl+Alt+M)
With mirror mode on, every **left or right click** you make in a client is repeated at the **same spot** in every other client. Use it to press the same button everywhere at once, for example Accept, a hotbar button, or a dialog option.

1. Press **Ctrl+Alt+M**, or click **Mirror On/Off** in the control panel. **MIRROR ON** appears at the top-left of the screen.
2. Small yellow markers follow your pointer in the other clients, showing exactly where each click will land.
3. Click as normal. Your click happens first, then the app briefly switches to each other client, clicks the same spot, and comes back. This is the same quick switching broadcast uses, for the same reason: EverQuest only accepts input in the window in front.
4. Press **Ctrl+Alt+M** again to turn it off.

Things to know:
- Spots are relative to each window's size, so mirroring works across different slot sizes. It works best when all clients use the **same UI layout**.
- Clicks in the 3D world land on the same *screen* spot, which shows something different in each client's camera. Use mirror mode for buttons, not for clicking on mobs.
- Dragging (moving items, resizing windows) is not mirrored, only clicks.
- Turn it off before rearranging your UI or typing in chat.
- **If the markers move but the other clients don't click:** raise `ClickDelay` in `[Mirror]` (default 60 ms; try 100–150). Also raise `MaxBGFPS` in eqclient.ini to 30–60 so background clients react faster (see [Making switching faster](Broadcasting#making-switching-faster)). After each mirrored click the app shows **"Mirrored Left click to N client(s)"**. If N is 0, the other clients couldn't be brought to the front, so check the app is running as administrator.
- `[Mirror]` settings: `MarkerColor`, `ClickDelay`, `HoldTime` (how long the button is held, default 40 ms), `StayDelay` (how long to stay in the client you clicked in before hopping away, default 50 ms), `ShowFeedback`.

## Mouse button 4 (one-off mirrored click)
Press **mouse button 4** (the back button on the side of most mice) over a client to make one mirrored left-click there and in every other client, without turning mirror mode on. Change or disable it with `MouseBroadcast=` in `[Hotkeys]` (leave it empty to disable).

---
← [Broadcasting (how it works)](Broadcasting) · [Home](Home) · [Clickable views (Video FX)](Clickable-views) →
