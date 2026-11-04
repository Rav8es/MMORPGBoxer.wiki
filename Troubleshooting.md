| Problem | Cause and fix |
|---|---|
| An error message when MMORPG Boxer starts | Update to the latest version (download the installer from the releases page if the app can't start), and send the message if it persists. |
| Mouse lines up in only one client | Set the DPI override to **Application** (see [Turn off Windows scaling](First-time-setup#turn-off-windows-scaling-for-everquest-required-on-4k)). Then close **all** clients and relaunch with the app running, so each one starts in its slot. |
| Mouse is off in one client | That client was moved after it started. Close it and relaunch it with the app running. Don't drag clients. |
| One client draws a smaller picture than its window (black space right and below) | It was arranged while still starting up. **Quick fix:** in that client press Alt+O → Display and choose its windowed resolution again, or close it and start it again. To prevent it, raise `SettleTime` (try 20000) and start clients with Launch All. |
| A client draws a small picture with black around it, or looks stretched after Arrange | EverQuest doesn't redraw when its window is resized while it's running. Close that client and start it again. |
| A client's picture keeps changing size | That slot's window may be too wide for EverQuest (full-width slots). Use a layout whose slots are 1920×1080 or smaller (for example Top Center + 2 Bottom). |
| A client looks stretched or squashed | EverQuest's own size doesn't match its window. Make sure `WindowedWidth/Height` match the grid `Width/Height`, then restart that client, or re-select 1920×1080 in Alt+O → Display. |
| All clients open on top of each other | They were started too quickly from LaunchPad. Start them one at a time, or use Launch All. |
| A client isn't arranged | It's still settling (wait about 15 s), it's beyond the `Slots` count, or it kept fighting the layout. Press Ctrl+Alt+G. |
| Launch All says it can't find eqgame.exe | Fix `EQPath`. |
| Launch All starts the client but it closes | The game needs patching. Run LaunchPad once, then try again. |
| Broadcast or key maps do nothing | Run MMORPG Boxer as administrator (`RunAsAdmin=1`, accept the Windows prompt). Then see [If broadcasting still doesn't work](Broadcasting#if-broadcasting-still-doesnt-work). |
| Typing in chat spams other clients | Pause the app with Ctrl+Alt+P while typing, or turn broadcast off. |
| A hotkey error appears at startup | A hotkey in the INI is invalid. Fix or clear it. |
| Views are black | The source client is minimized or closed. |
| A client's picture is stretched or cut off after logging out or changing screens | EverQuest reloaded another slot's resolution from the shared eqclient.ini. The app re-syncs the client automatically a few seconds later; if it doesn't, press **Ctrl+Alt+G** (Arrange). |
| A view shows a different area than you selected | Send MMORPGBoxer.log: it has a "view ..." line for each view showing how it lined up. |
| A view click lands in the wrong place | Delete it (Ctrl+Alt+D) and re-create it after the clients are arranged. |
| Account name isn't filled in | Set it in the control panel (click the slot, type the Account name, Save), and start clients with **Launch All**. Clients started from LaunchPad don't get it. |
| Control panel says "opened off-slot, restart it" | That client opened somewhere other than its slot, so its mouse is off. Close it and start it again with MMORPG Boxer running. Start clients one at a time, or use Launch All. |
| Clients stay muted after MMORPG Boxer crashed | Open the Windows Volume Mixer and unmute the `eqgame.exe` entries, or start MMORPG Boxer and press Ctrl+Alt+O twice. |
| Nothing responds | The app may be paused (Ctrl+Alt+P), or not running. Check for the tray icon. |
| A button is greyed out, or a hotkey only shows "isn't available for ..." | The chosen game's rules don't allow that feature (see [Supported games](Supported-games)). |
| EverQuest II, Monsters & Memories or EVE Online: Launch All can't find the launcher | Set the game's folder in the Setup Wizard (Ctrl+Alt+W): the folder with `LaunchPad.exe`, `MnMLauncher.exe` or `eve-online.exe`. |
| EverQuest II, Monsters & Memories or EVE Online: a window keeps jumping back to its own size | Play in windowed mode and set the game's windowed resolution to the slot's size. Send MMORPGBoxer.log if it keeps happening. |

---
← [Configuration reference (MMORPGBoxer.ini)](Configuration-reference) · [Home](Home) · [Updates and diagnostics](Updates-and-diagnostics) →
