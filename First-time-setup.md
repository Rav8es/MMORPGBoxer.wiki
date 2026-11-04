## Setup Wizard (easiest)
The **Setup Wizard** opens by itself the first time you start MMORPG Boxer. Open it again any time with **Ctrl+Alt+W**, the **Setup Wizard...** button in the control panel, or the tray menu. It walks you through seven steps:

1. **Welcome:** the **game**, its folder (with a **Browse...** button and a check that the game is there), and whether MMORPG Boxer runs as administrator. Changing the game restarts the app with that game's own setup.
2. **Number of slots:** how many clients you play at once (1–8, or 1–3 for Monsters & Memories).
3. **Characters & accounts:** for each slot, a label (for example *Tank*), the character's **in-game name** (used by follow and assist), the account name and a resolution. No passwords are stored.
4. **Layout:** pick a layout from the list and see a **live preview** of where each slot will go, labelled with its names, with an explanation of the layout. Choose whether windows stay above the taskbar and whether borders are removed.
5. **Team & performance:** separate EverQuest settings for each character, how CPU cores are shared, and frame-rate caps for slot 1 and the other slots (active and background). It also lists the team command hotkeys.
6. **Features:** sound only from the active client, the coloured frame, the button bar, opening the control panel on start, filling in the account name at login, which keys are broadcast, tooltips, checking for updates, and the appearance (System, Light or Dark).
7. **Finish:** a summary of everything. Click **Finish** to save, and MMORPG Boxer restarts with your settings.

The steps adapt to the game: features it doesn't allow are greyed out.

**Cancel** closes the wizard without saving and stops it opening by itself. For EverQuest you'll still need to do the [scaling step](#turn-off-windows-scaling-for-everquest-required-on-4k) yourself, since the wizard can't change Windows settings for the game.

## Turn off Windows scaling for EverQuest (required on 4K)
1. Close all EverQuest clients.
2. Right-click **eqgame.exe** in your EverQuest folder and choose **Properties**.
3. Go to the **Compatibility** tab and click **Change high DPI settings**.
4. Check **Override high DPI scaling behavior** and choose **Application**.
5. Click OK twice.

If you skip this, the mouse only lines up in the top-left client. The app warns you if it detects this problem.

For the other games, do the same only if the mouse doesn't line up with where you point: the game file is `EverQuest2.exe`, `mnm.exe` or `exefile.exe` (EVE's is in its `bin64` folder).

## Check eqclient.ini
*EverQuest only.* In your EverQuest folder, `eqclient.ini` should contain:
```
[Defaults]
WindowedMode=TRUE
[VideoMode]
WindowedWidth=1920
WindowedHeight=1080
```
You don't need to set `WindowedModeXOffset` and `WindowedModeYOffset` yourself. With `PrepareIni=1`, the app writes them before each client starts, so each client opens in its own slot.

## Set up MMORPGBoxer.ini by hand (optional)
The Setup Wizard and the control panel cover everything here; editing the file is only needed for the finer settings in the [configuration reference](Configuration-reference). Press **Ctrl+Alt+H** to open the control panel, then click **Edit Config**.
1. Check that **`EQPath`** points to your EverQuest folder.
2. Set **`Slots`** to the number of clients you play, from 1 to 8.
3. Give each slot a name and username, either in the **Characters & Accounts** window (Ctrl+Alt+A) or under **`[Characters]`** and **`[Usernames]`**. The names are labels for window titles and for Launch All.
   ```
   [Characters]
   1=Tank
   2=Healer
   3=DPS1
   4=DPS2
   ```
4. Save the file and press **Ctrl+Alt+R** to reload.

---
← [Supported games](Supported-games) · [Home](Home) · [Daily use](Daily-use) →
