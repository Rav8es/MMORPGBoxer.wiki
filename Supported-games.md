## Choosing the game
Pick the game in the **Game** box at the top of the control panel or on the first page of the Setup Wizard. Each game keeps its own slots, layouts and settings: EverQuest uses `MMORPGBoxer.ini`, the others `MMORPGBoxer-<game>.ini` (for example `MMORPGBoxer-EVEOnline.ini`). Switching restarts MMORPG Boxer; the first time you switch to a game, its Setup Wizard opens.

## What each game gets
Every game follows its publisher's rules about software. Features a game doesn't allow are greyed out, and their hotkeys only show a message:

| | EverQuest | EverQuest II | Monsters & Memories | EVE Online |
|---|---|---|---|---|
| Layouts, slot switching, toolbar, panel | yes | yes | yes | yes |
| Sound from the active client, CPU settings | yes | yes | yes | yes |
| Clickable views | yes | yes | yes | no |
| Broadcasting, mirror mode, mouse-button-4 click, team commands, key maps | yes | no | no | no |
| Most slots | 8 | 8 | 3 | 8 |
| Launch All | starts the clients | opens LaunchPad | opens the M&M launcher | opens the EVE launcher |
| eqclient.ini features (per-character settings, frame-rate caps, login name) | yes | no | no | no |

## Why
- **EverQuest II:** boxing is allowed, but Daybreak's stated policy is that software may not issue simultaneous commands to several characters.
- **Monsters & Memories:** boxing is allowed only on its 3-box server (Nunavoth), and every character must be played by hand.
- **EVE Online:** multiboxing is allowed, but CCP bans input broadcasting and multiplexing, and overlays that use parts of other clients to act in them. Window positions and arrangements are allowed. MMORPG Boxer also keeps EVE's own window titles (`EVE - <character>`).

The publishers' own pages are linked in [Official rules for each game](Rules-and-fair-play#official-rules-for-each-game).

## Starting the other games
For the games started from their own launcher, start each character from the launcher (with LaunchPad, start it again for each account). MMORPG Boxer puts each window into the next free slot as it opens; Ctrl+Alt+F1… moves a client to another slot. Play in **windowed** mode, and set frame-rate limits in the game's own options.

Support for EverQuest II, Monsters & Memories and EVE Online is new. If a client keeps jumping back to its own size when MMORPG Boxer arranges it, set the game's windowed resolution to the slot's size, and send MMORPGBoxer.log.

---
← [Installation](Installation) · [Home](Home) · [First-time setup](First-time-setup) →
