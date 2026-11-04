*EverQuest only.*

Key maps are custom hotkeys that send a key to chosen clients, optionally rotating through them.

```
[KeyMap.NukeRotation]
; Shift+F10
Hotkey=+F10
; first press: slot 3 presses 6
Step1=3:6
; second press: slot 4 presses 6
Step2=4:6
; back to Step1 after 10 s idle
ResetAfter=10
```
- **`Hotkey`:** the trigger, only active while an EQ window is active.
- **`StepN`:** the actions for the Nth press. With several steps, each press runs the next one (round robin).
- **Action format:** `Target:Key`. Join several actions in one step with `&&`.
  - **Target:** `All`, `Others`, `Active`, a slot number (`2`), or a group name from `[Groups]`.
  - **Key:** one AutoHotkey key, for example `{F1}`, `5`, `+2` (Shift+2) or `{Numpad5}`.
- **`Focus:N`** switches to slot N, for example `Step1=Healers:5 && Focus:2`.

Built-in examples:
| Key map | Hotkey | Does |
|---|---|---|
| AssistAll | F11 | All other clients press F11 (put an `/assist` there) |
| FollowMe | F12 | All other clients press F12 (put a `/follow` there) |
| NukeRotation | Shift+F10 | Slot 3, then slot 4, press 6 |
| HealAndBack | Shift+F9 | The Healers group presses 5 |

**Note:** key maps that target *other* clients use background sending, which EverQuest may ignore, the same problem broadcast had. If a key map doesn't reach the other clients, use broadcast or a clickable view instead.

Groups are defined like this:
```
[Groups]
Healers=2
DPS=3,4
Party=1,2,3,4
```

---
← [Team and Performance](Team-and-Performance) · [Home](Home) · [Configuration reference (MMORPGBoxer.ini)](Configuration-reference) →
