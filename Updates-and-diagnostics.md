## Updates
MMORPG Boxer updates itself from its GitHub releases.
- **Automatic check:** about 15 seconds after it starts, it checks for a newer version (`CheckOnStart=1` in `[Update]`). If there is one, a window shows **what's new**, with **Update now**, **Later** and **Skip this version**.
- **Check by hand:** the **Check for Updates** button in the control panel, or **Check for Updates...** in the tray menu.
- **Update now:**
  1. The app downloads the new installer.
  2. It checks the download's SHA-256 checksum against the one published with the release. If they don't match, nothing is installed.
  3. It closes, installs the update silently, and starts again.
  Your settings, layouts, views and log are kept. Your installer choices are kept too: AutoHotkey Dash isn't reinstalled, and a desktop shortcut is only recreated if you had one.
- **Version number:** shown in the control panel, the **?** hotkey list, and the tray icon tooltip.
- `[Update]` settings: `Repo` (the GitHub repository, `owner/name`; empty uses the built-in one), `CheckOnStart` (1/0), `SkipVersion` (set by *Skip this version*).

## Diagnostics
If windows don't end up where they should, click **Diagnostics...** in the control panel (or the tray menu). It writes **MMORPGBoxer-diagnostics.txt** next to the script, opens it in Notepad, and copies it to the clipboard. It shows:
- your screen, border size and eqclient.ini values,
- for every slot, where it **should** be and where its window and picture **actually** are,
- the recent **MMORPGBoxer.log**: every client found, settled, arranged, and anything that moved it afterwards (with a check 1 s and 5 s after each arrangement).

Send that file to whoever is helping you fix a layout problem. The log is cleared automatically when it grows past 1 MB.

---
← [Troubleshooting](Troubleshooting) · [Home](Home) · [Rules and fair play](Rules-and-fair-play) →
