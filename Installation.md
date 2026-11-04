## With the installer (recommended)
1. Run **MMORPGBoxer-Setup.exe**. No administrator rights are needed to install.
   - Windows SmartScreen may say it *protected your PC*, because the installer isn't code-signed. Click **More info → Run anyway**.
2. Choose what to install:
   - **MMORPG Boxer** (always): the app, its icon, this guide, and its own private copy of **AutoHotkey v2**.
   - **AutoHotkey v2 with AutoHotkey Dash** (on by default): installs AutoHotkey for your Windows user, using AutoHotkey's own installer. That adds **AutoHotkey Dash** and the AutoHotkey help to the Start Menu, and lets you open `.ahk` scripts by double-clicking. MMORPG Boxer works with or without it.
   - **Desktop shortcut** (on by default).
   - **Start MMORPG Boxer when Windows starts** (off by default). Because the app runs as administrator, Windows asks for permission each time you sign in.
3. Pick the install folder. The default is `%LOCALAPPDATA%\Programs\MMORPG Boxer`.
4. On the last page, leave **Start MMORPG Boxer** ticked. Windows asks for administrator permission; click **Yes**. Games such as EverQuest run as administrator, and the app can only send keys and clicks to them if it does too.
5. The **Setup Wizard** opens and walks you through the rest (see [Setup Wizard](First-time-setup#setup-wizard-easiest)).

**Start Menu → MMORPG Boxer** has shortcuts to the app, this guide (**MMORPG Boxer Guide**), the settings folder and the uninstaller. **Settings** (`MMORPGBoxer.ini`, plus `MMORPGBoxer-<game>.ini` for the other games) and the log live in the install folder. Installing a newer version over the top keeps them.

**Coming from EQ Boxer Pro:** the installer finds your old install, copies `EQBoxer.ini` to `MMORPGBoxer.ini` (and the log), keeps "start when Windows starts" and the desktop shortcut if you had them, and removes the old files, shortcuts and uninstall entry. Copies without the installer pick up an `EQBoxer.ini` in the same folder by themselves.

**Uninstall:** use *Settings → Apps → Installed apps → MMORPG Boxer → Uninstall*, or the Start Menu shortcut. It asks whether to also delete your settings. If you installed AutoHotkey with Dash, it stays installed; uninstall it separately under *Installed apps → AutoHotkey* if you want.

## Without the installer
1. Install AutoHotkey v2 from https://www.autohotkey.com.
2. Put `MMORPGBoxer.ahk` in its own folder (for example `Documents\MMORPGBoxer`) and double-click it. Accept the administrator prompt.
3. On the first run the app creates **`MMORPGBoxer.ini`** in the same folder.

---
← [Requirements](Requirements) · [Home](Home) · [Supported games](Supported-games) →
