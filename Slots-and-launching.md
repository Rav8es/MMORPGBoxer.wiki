- A **slot** is a numbered position (1–8). Each slot has a screen position and, optionally, a character name.
- Each client's window title becomes **`EQ<slot> - <name>`**, for example `EQ2 - Healer` (for every game except EVE Online, which keeps its own `EVE - <character>` titles). After a reload, clients go back to their slots based on these titles, or otherwise by where they are on screen.
- The rest of this section describes **EverQuest**. For the other games, Launch All opens the game's launcher and each window goes into the next free slot as it opens (see [Supported games](Supported-games)); settling and title-bar hiding work the same way.
- **Launch All** runs `eqgame.exe patchme` from `EQPath` for each named slot that has no client yet. It waits for each window before starting the next.
  - `patchme` skips LaunchPad and goes straight to the login screen, so patch with LaunchPad first after every game update.
- **Before each launch** (`PrepareIni=1`), the app writes the slot's position and size into eqclient.ini, so EverQuest opens exactly in its slot. This matters because EverQuest maps the mouse from the position it started at. Moving a client afterward makes the mouse drift.
- **Settling:** the app leaves a new client alone until its window size has stayed the same for `SettleTime` ms (15 seconds by default), because EverQuest resizes itself while starting. Touching it earlier can leave it drawing a smaller picture than its window.
- **One after another:** Launch All starts the next client `LaunchDelay` ms (5 seconds) after the previous one's window has opened. By then EverQuest has read its position and size, so clients don't open on top of each other. Each client is arranged as soon as it has settled, while the others are still starting. If a client ever opens in another slot's place, raise `LaunchDelay` (try 10000).
- **Opens in place:** the position written to eqclient.ini allows for the title bar and border, so each client's picture opens exactly in its slot instead of a title bar's height lower. A slot as wide or as tall as the screen has to open slightly smaller (Windows won't open a bordered window bigger than the screen); it's widened to fill its slot about 4 seconds after it opens, and re-synced once it has settled so EverQuest draws at the full size.
- **Title bar hidden straight away:** with the default `BorderMode=Clip`, a client's title bar is hidden as soon as its window appears, while it is still loading. Hiding it this way doesn't move or resize the window, so it's safe during start-up. Until the client is arranged, its picture may sit slightly below or beside its slot.
- **Arranged once:** after the client has settled, the app moves it so its picture sits exactly on its slot, then leaves its size alone. Fighting EverQuest over size makes the picture shrink, grow or stretch.
- **Hidden title bars stay hidden:** the app checks several times a second and hides a title bar again if it comes back. It doesn't otherwise touch a client that's already been arranged.
- If a client isn't in its slot, the control panel shows **"not in its slot, restart it"**. Close that client and start it again.
- Clients beyond the `Slots` count are left alone.

## Character and account names
Each slot has a **character name** and an **account name** (your EverQuest login name).

**In the control panel (easiest):**
1. Open the control panel (**Ctrl+Alt+H**, or the **Panel** button on the toolbar). All slots are listed with their character and account names.
2. Click a slot in the list.
3. Type the **Character** and **Account name** in the boxes under the list, and click **Save**.

You can also use the **Characters & Accounts** window: press **Ctrl+Alt+A**, or use the button in the control panel or the tray menu.

Window titles, the toolbar and Launch All update immediately.

- **Account names:** Launch All starts each client with EverQuest's own `/login:<account>` option, so the account name is already in the login box. You type the password yourself.
- **No passwords:** the app doesn't store any passwords. Earlier versions could save them in Windows Credential Manager. This version deletes any it finds and keeps only the username.
- **Where they're saved:** usernames live in `[Usernames]` in MMORPGBoxer.ini, and names in `[Characters]`.
- **Skipping a slot:** an empty name means Launch All skips that slot.

---
← [Control panel, toolbar and tray menu](Control-panel-toolbar-and-tray-menu) · [Home](Home) · [Window layouts](Window-layouts) →
