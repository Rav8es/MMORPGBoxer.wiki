*EverQuest only. The rules of the other supported games don't allow it (see [Supported games](Supported-games)).*

Broadcasting means that **one key press is repeated once in every client**. Press `1` in your tank's window and every client presses its own hotbar button 1. All 12 hotbar keys (`1`–`0`, `-`, `=`) are broadcast by default.

## Turning it on
1. Click into any EverQuest client.
2. Press **Ctrl+Alt+B**. **BROADCAST ON** appears at the top-left of the screen.
3. Press a broadcast key (by default the 12 hotbar keys `1`–`0`, `-` and `=`). Each client presses that key in turn.
4. Press **Ctrl+Alt+B** again to turn it off. The label disappears.

Broadcast only reacts while an **EverQuest window is active**. Pressing `1` in Notepad does nothing.

## What happens when you press a key (Switch method, default)
```
You press 1 in slot 1
  -> slot 1 presses 1, and the app waits StayDelay ms so slot 1 reads it
  -> app switches to slot 2, waits SwitchDelay ms, presses 1
  -> app switches to slot 3, waits SwitchDelay ms, presses 1
  -> app switches to slot 4, waits SwitchDelay ms, presses 1
  -> app switches back to slot 1
```
- The whole sequence takes about 0.1–0.3 seconds with 4 clients.
- Modifier keys you're holding still apply: **Shift+1** becomes Shift+1 in every client, which is useful for hotbar pages.
- Holding a key doesn't repeat it: one press is one action per client.

## Making switching faster
Every hop waits for the client to notice it is in front. EverQuest redraws background clients only `MaxBGFPS` times per second, and that is the main source of lag:
- In `eqclient.ini` under `[Options]`, set **`MaxBGFPS=30`** (or 60). You can also set the background frame rate in-game under Alt+O → Display. At 9 FPS each hop can take over 100 ms. At 60 FPS it takes about 16 ms. A higher value uses more graphics power.
- Then lower `SwitchDelay` (`[Broadcast]` and `[VFX]`, default 20) until clicks or keys start getting missed, and go back up a little.

It can't be fully instant: that would mean hooking into the game itself, which this app deliberately doesn't do.

## Why the Switch method exists
EverQuest reads the keyboard only while its window is in front. Keys sent to background windows (the **Send** method, and what earlier versions of this app did) are usually ignored. That's why broadcasting appeared to do nothing.

This app uses only normal Windows features and never hooks into the game, so it briefly brings each client to the front instead.

## Which keys are broadcast
Set in `[Broadcast]`:
```
Mode=Whitelist
Keys=1,2,3,4,5,6,7,8,9,0,-,=
Method=Switch
SwitchDelay=20
```
- **Whitelist:** only the listed keys are broadcast. This is the default and is recommended.
- **Blacklist:** every key **except** the listed ones is broadcast. This doesn't suit the Switch method, because every letter you type would hop between all clients.
- Keys that a key map uses are never broadcast.
- Key names use AutoHotkey names: `a`, `1`, `F5`, `Numpad3`, `Space`, `-`, `=` and so on.

## Movement
The Switch method presses keys once, so **holding W to run is not copied**. To move a group, use EverQuest's `/follow`. The example key map `FollowMe` (F12) makes every other client press its F12. Put a `/follow` social on F12 in those clients.

## If broadcasting still doesn't work
| Symptom | Fix |
|---|---|
| Keys do nothing at all in EQ, and no "Broadcast 1 -> …" message appears | EverQuest runs as administrator, so MMORPG Boxer must too. Leave `RunAsAdmin=1` and accept the Windows prompt when the app starts. The startup message says **(admin)** when this is right. |
| No **BROADCAST ON** label | Click into an EQ window first, then press Ctrl+Alt+B. Check that the app isn't paused (Ctrl+Alt+P). |
| Label shows, but other clients don't react | Make sure `Method=Switch` (or that the line is missing). Raise `SwitchDelay` to 60–100 and reload. |
| The other clients react, but the client you pressed the key in doesn't (for example `=` Sit/Stand only sits slots 2 and 3) | That client lost focus before it read the key. Raise `StayDelay` in `[Broadcast]` (default 50) to 80–120 and reload. |
| Only some clients react | Those clients aren't in a slot. Open the control panel and check that each one shows "running". If not, click into it and press Ctrl+Alt+F<n> to assign it. |
| The key reaches the wrong hotbar button | That client has a different hotbar setup or page. Broadcast presses the same *key*, not the same *spell*. |
| Screen flickers when broadcasting | That's normal with the Switch method, since each client is brought forward briefly. |
| The key you press does nothing at all | It's used by a key map, or not in the `Keys=` list. |

---
← [Window layouts](Window-layouts) · [Home](Home) · [Mirror mode and mouse broadcast](Mirror-mode-and-mouse-broadcast) →
