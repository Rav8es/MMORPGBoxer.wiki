Keep comments on their own lines. A `;` after a value becomes part of the value. After editing, press **Ctrl+Alt+R**.

EverQuest's settings are in `MMORPGBoxer.ini`; each other game has its own `MMORPGBoxer-<game>.ini` with the same sections. `[General] Game` in `MMORPGBoxer.ini` holds the game that's chosen.

## [General]
| Key | Default | Meaning |
|---|---|---|
| Game | `EverQuest` | (MMORPGBoxer.ini only) the chosen game: `EverQuest`, `EverQuest II`, `Monsters & Memories` or `EVE Online` |
| EQPath | `C:\Users\Public\Daybreak Game Company\Installed Games\EverQuest` | The game's folder (for the other games, the folder with its launcher) |
| EQExe | `eqgame.exe` | Game executable (`EverQuest2.exe`, `mnm.exe`, `exefile.exe`) |
| LaunchArgs | `patchme` | Arguments for Launch All |
| LaunchDelay | `12000` | ms between launches (after the previous client has settled) |
| Slots | `4` | Slots in use (1–8) |
| Monitor | `1` | Monitor number for the layout |
| Layout | `Grid` | `Grid`, `Swap`, a preset name, or one of your `[Layout.Name]` layouts |
| AutoArrange | `1` | Keep clients in their slots automatically |
| HideBorders | `1` | Hide title bars and borders |
| BorderMode | `Clip` | `Clip` = show only the picture area (reliable). `Strip` = remove the title bar |
| SwapOnActivate | `1` | Swap layout: activating a client moves it to main |
| SettleTime | `15000` | ms a new client must be stable before arranging |
| PrepareIni | `1` | Write slot position into eqclient.ini before launch |
| UseWorkArea | `1` | Fit layouts above the taskbar (1) or use the whole screen (0) |
| ShowPanelOnStart | `1` | Open the control panel when MMORPG Boxer starts |
| ShowTooltips | `1` | Show what each button does and its shortcut when you point at it |
| Appearance | `System` | `System` (follow Windows' app mode), `Light` or `Dark` |
| RunAsAdmin | `1` | Restart MMORPG Boxer as administrator (needed when EverQuest runs as admin) |

## [Characters]
`slot=name`, for example `1=Tank`. You can also edit these in the control panel. Launch All starts a client for every named slot.

## [Groups]
`name=slot,slot,...`, used as key map targets.

## [Login]
| Key | Default | Meaning |
|---|---|---|
| UseLoginArg | `1` | Launch with `/login:<username>` so EverQuest pre-fills the username |

## [Resolutions]
`slot=WidthxHeight`, for example `1=2560x1440`. Empty = fill the slot's space. Set in the control panel or Setup Wizard.

## [Usernames]
`slot=account name`, for example `1=myaccount`. Set these in the control panel. No passwords are stored anywhere.

## [Audio]
`FollowActive` (1/0): only the active client makes sound.

## [Toolbar]
| Key | Default | Meaning |
|---|---|---|
| Show | `1` | Show the bar at startup |
| Vertical | `0` | 1 = buttons in a column |
| FontSize | `12` | Text size 7–36. Buttons and spacing grow with it |
| Opacity | `100` | 20–100 (100 = solid) |
| Color | `1E1E1E` | Bar background (RRGGBB) |
| ButtonColor | `3A3A3A` | Buttons |
| TextColor | `FFFFFF` | Button text |
| OnColor | `2E7D32` | Toggles that are on, and the active slot |
| X / Y | (saved) | Where you last dragged the bar |

## [Update]
`Repo` (GitHub `owner/name`, empty = built-in), `CheckOnStart` (1/0), `SkipVersion`.

## [Mirror]
`MarkerColor` (RRGGBB), `ClickDelay` (ms to let a client notice the pointer before clicking, default 60), `HoldTime` (ms the button is held, default 40), `StayDelay` (ms to stay in the client you clicked in before hopping to the others, default 50), `ShowFeedback` (1/0). Clickable views use the same click settings.

## [Highlight]
`Enabled` (1/0), `Color` (RRGGBB), `Thickness` (pixels): the frame around the active client.

## [Grid]
`Columns`, `Width`, `Height`: grid shape and cell size.

## [Layout.Name]
Your own layouts: `slot=x,y,width,height`, in pixels from the monitor's top-left. Created by **Save Layout...** or by hand.

## [SwapLayout]
`Main` and `Small1`–`Small7` as `x,y,width,height`, relative to the monitor's top-left.

## [Broadcast]
`Mode` (Whitelist/Blacklist), `Keys`, `Method` (Switch/Send), `SwitchDelay`, `StayDelay` (ms to stay in the client you pressed the key in before hopping to the others, default 50), `ShowFeedback` (1 = show "Broadcast 1 -> 4 client(s)" after each key).

## [Profiles]
`PerCharacter` (1/0, EverQuest): each character keeps its own eqclient.ini in the Profiles folder. See [Team and Performance](Team-and-Performance).

## [InGameNames]
`slot=character name in EverQuest`, used by follow and assist.

## [CPU]
`Slot<n>` (`all`, or core numbers like `0-3,8`), `Priority<n>` (Normal, Above normal, High, Below normal), `MainSlot` (the slot Auto-assign gives cores of its own).

## [FPS]
`Slot<n>=<active>,<background>` (EverQuest): frame-rate caps written into eqclient.ini before the client starts. Empty = keep EverQuest's own.

## [Team]
`StopFollowKey` (default `Down`): the key that walks backwards and breaks `/follow`.

## [Hotkeys]
See the [hotkey reference](Hotkey-reference). Leave a value empty to disable that hotkey.

## [KeyMap.Name]
See [Key maps](Key-maps).

## [VFX]
See [Clickable views](Clickable-views).

---
← [Key maps](Key-maps) · [Home](Home) · [Troubleshooting](Troubleshooting) →
