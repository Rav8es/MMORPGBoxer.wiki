The panel opens automatically when MMORPG Boxer starts (turn this off with `ShowPanelOnStart=0` in `[General]`). Open or close it any time with **Ctrl+Alt+H**, the **Panel** button on the toolbar, or by double-clicking the tray icon. Closing it with the X only hides it; MMORPG Boxer keeps running in the tray.

- **Game:** which game is set up. Choosing another one restarts the app with that game's own slots, layouts and settings (see [Supported games](Supported-games)).
- **Slot list:** every slot with its character name, account name, resolution and whether it's running. Click a slot to edit its names in the boxes below the list. Double-click a slot to switch to that client.
- **Layout:** shows the layout in use. **Layouts...** opens the [Layouts window](Window-layouts#the-layouts-window).
- **Buttons:** Launch All, Arrange, Save Layout..., Mirror On/Off, Broadcast On/Off, Views On/Off, Clickable Views..., Characters..., Show/Hide Toolbar, Setup Wizard..., Edit Config, Reload Config, Team & Performance..., Team Commands..., Diagnostics..., Check for Updates. Buttons for features the game doesn't allow are greyed out; point at one to see why.
- **Show tooltips with shortcuts:** turns the button tooltips on or off.
- **Appearance:** **System** (follows Windows' light or dark app mode, and switches when Windows does), **Light** or **Dark**. It applies to the control panel, every other window of the app, and its menus. The toolbar keeps its own colours (its **Bar** menu). `Appearance` in `[General]`.
- **Number of slots:** choose 1–8 (1–3 for Monsters & Memories). The app saves the setting and reloads.
- **Status line** (at the bottom): what the app just did, then the layout, broadcast, mirror and views state and the client count.

The tray menu (right-click the tray icon) has Control Panel, Show/Hide Toolbar, Launch All, Characters & Accounts..., Layouts..., Clickable Views..., Team & Performance..., Setup Wizard..., Diagnostics..., Check for Updates..., Online Guide (this guide, on the wiki), Arrange, Edit Config, Reload Config and Exit. The **?** button on the toolbar lists every shortcut and offers to open the guide.

## Sound from the active client only
By default (`FollowActive=1` in `[Audio]`), only the client you're playing in makes sound. All the other game clients are muted, and the sound follows you as you switch.
- Switch it with **Ctrl+Alt+O** or the **Sound** button on the toolbar. **Sound: Active** means only the active client is heard, and **Sound: All** means every client is heard.
- If you click away from the game (to Discord, a browser, the desktop), the last client you played keeps its sound.
- It uses the same per-program mute as the Windows **Volume Mixer**, so you'll see the other game entries (for example `eqgame.exe`) muted there. When you turn it off or quit MMORPG Boxer, every client is unmuted.
- It works on your **default playback device**. If the game plays through a different device, set that device as the default in Windows Sound settings.

## On-screen toolbar
A button bar that stays on top of the game, so you don't need to remember hotkeys. Show or hide it with **Ctrl+Alt+K**, the **X** on the bar, the tray menu, or the control panel.

```
:: | 1 Tank | 2 Healer | 3 DPS1 | Broadcast | Mirror | Views | Sound | Edit Views | Team | Arrange | Layout | Launch All | Pause | Panel | Bar | ? | X
```
That's the EverQuest bar. For the other games, buttons for features the game doesn't allow (Broadcast, Mirror, Team, and for EVE Online also Views and Edit Views) are left off.
- **Slot buttons** switch to that client. The client you're in is marked with `>` and shown in the ON colour.
- **Broadcast, Mirror, Views, Sound, Pause** are toggles. They change text and turn the ON colour (green by default) while active.
- **Edit Views** opens the Clickable Views window. **Team** opens the team commands menu. **Arrange** fixes misplaced windows. **Layout** opens the Layouts window. **Launch All** starts the clients (or the game's launcher). **Panel** opens the control panel.
- **Bar** opens the bar's settings menu. **?** lists every hotkey. **X** hides the bar.
- Point at a button to see what it does and its keyboard shortcut.
- Clicking the bar **never takes focus from your game**, so buttons act on the client you're playing in.
- **Move it:** drag the `::` grip on the left (or any gap between buttons). The position is remembered.

**Customising the bar**
| To change | How |
|---|---|
| **Size** (text, buttons and spacing together) | Hold **Ctrl** and scroll the mouse wheel over the bar, or right-click → **Size** |
| **Transparency** | Hold **Shift** and scroll over the bar, or right-click → **Transparency** (100% = solid, down to 20%) |
| **Bar colour** | Right-click → **Bar colour** |
| **Button colour** | Right-click → **Button colour** |
| **Text colour** | Right-click → **Text colour** |
| **ON / active colour** | Right-click → **ON / active colour** (toggles that are on, and the slot you're in) |
| **Horizontal / vertical** | Right-click → **Lay out vertically / horizontally** |
| **Back to defaults** | Right-click → **Reset look** |

Each colour menu has 15 ready-made colours plus **Custom...**, which opens the Windows colour picker. You can also right-click by clicking the **Bar** button. Every setting is saved in `[Toolbar]` in MMORPGBoxer.ini.

While broadcasting is on, a **BROADCAST ON** label stays at the top-left of the screen.

---
← [Hotkey reference](Hotkey-reference) · [Home](Home) · [Slots and launching](Slots-and-launching) →
