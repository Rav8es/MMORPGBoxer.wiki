Open **Team & Performance...** in the control panel or the tray menu. It lists every slot. Click one, change its settings, then click **Save**.

CPU cores and priority work for every game. In-game names, team commands, frame-rate caps and the separate settings file per character are EverQuest only.

## In-game names
Type each slot's **character name as it is in EverQuest** (for example *Danadaf*). Follow and assist use it to target that character. The slot's label (*Tank*, *Healer*) can stay as it is.

## Team commands (follow, assist, formations)
Use the **Team** button on the toolbar, **Team Commands...** in the control panel, or the hotkeys. They act from the client you're in, and the app types EverQuest's own commands into each other client in turn, the same way broadcast reaches them.

| Command | Default hotkey | What every other client does |
|---|---|---|
| Follow me | Ctrl+Alt+F | `/target <you>` then `/follow` |
| Follow in a line | (none) | Each follows the one before it, in slot order: a line behind you instead of a crowd |
| Stop following | Ctrl+Alt+X | Taps the walk-backwards key (`StopFollowKey`, default Down arrow), which breaks `/follow` |
| Assist me | Ctrl+Alt+T | `/assist <you>` (takes your target) |
| Attack my target | (none) | `/assist <you>` then `/attack on` |
| Back off | (none) | `/attack off` |
| Everyone sit / stand | (none) | `/sit on` / `/sit off` (you too) |

Give any of them a hotkey in `[Hotkeys]`: `FollowMe`, `FollowLine`, `StopFollow`, `AssistMe`, `AttackMyTarget`, `BackOff`, `SitAll`, `StandAll`.

The commands are typed into the chat box (Enter, the command, Enter), so leave the chat box empty. EverQuest needs a background frame rate of about 25 or more for `/follow` to keep up (see [Frame-rate caps](#frame-rate-caps)).

## CPU cores and priority
- **CPU cores:** `all` (normal), or the logical core numbers the client may use, for example `0-3` or `4-11,14`. The tooltip shows how many cores your PC has.
- **Priority:** Normal, Above normal, High or Below normal.
- **Auto-assign CPU Cores** gives your main slot (slot 1, or `MainSlot` in `[CPU]`) about a quarter of the cores to itself, at Above normal priority, and lets the other clients share the rest. **Reset CPU to Normal** undoes it.
- Settings apply straight away to running clients and to every client as it starts. Most PCs run fine with everything on `all`; try auto-assign if your main stutters when every client is busy.

## Frame-rate caps
**Max FPS** has two boxes: the cap while the client is the one you're in, and the cap while it's in the background. They're EverQuest's own settings (`MaxFPS` and `MaxBGFPS`), written for that client before it starts, so a change takes effect the next time the client starts. Leave both blank to keep what you set in EverQuest (Alt+O → Display). Lower background caps save CPU and graphics power, but keep them at about 25 or more so `/follow` works.

## Separate EverQuest settings for each character
With **Separate EverQuest settings file for each character** ticked (the default), each character keeps its own `eqclient.ini` (and `eqlsPlayerData.ini`, which holds the login screen's choices) in the **Profiles** folder next to the app:
- Before a client starts, its character's own copy is put in place, so each character keeps its own graphics settings, window size and frame-rate caps.
- While you play, EverQuest's `eqclient.ini` holds the settings of the client you're in. When that client re-reads it (for example when you log out to server select), it gets its own resolution, not another slot's. That stops the stretched picture after logging out.
- When EverQuest saves its settings, they go back into the copy of the client that saved them.
- The first time, every character starts from a copy of your current `eqclient.ini`, and the original is backed up to `Profiles\_original`.
- Profiles are named after the in-game name, or the slot's character label if there isn't one. Changing the name starts a new profile from the current settings.

This works by swapping files; nothing is injected into the game.

---
← [Clickable views (Video FX)](Clickable-views) · [Home](Home) · [Key maps](Key-maps) →
