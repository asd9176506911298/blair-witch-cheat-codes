# Nocturne - Cheat Codes

[← Back to index](README.md)

Type during gameplay (not case-sensitive) or press **F10**.

> **Note:** Toggles (God mode, freeze, debug options, etc.) are reset when you change chapters or missions.

## Player and Combat

| Code | Effect |
|---|---|
| `IWORKFORGOD` | Toggle God mode and fill health (fall deaths still happen) |
| `GIVEMEFAITH` | Restore health to 100 |
| `HELLFROZEOVER` | Freeze / thaw all enemies |
| `NUKEFART` | Kill enemies within range (1000 area damage) |
| `GIBNPLENTY` | Toggle gratuitous dismemberment |
| `MANUAL` | Manual aim |
| `AUTO` | Auto aim |

## Weapons and Ammo

| Code | Effect |
|---|---|
| `GETINTOMYBELLY` | All weapons except Baron, 500 silver / lithium / mercury rounds and holy bolts, God mode on, full health |
| `BIGSTICKOFDEATH` | Shotgun |
| `MEDIUMRARE` | Crossbow |
| `GOODTIMESMAN` | Dynamite |
| `BURNYOURASSOFF` | Flamethrower |
| `MEETMYPALTOMMY` | Tommy Gun |
| `SMILEYNOMORE` | Elephant Gun |
| `SUNOFGOD` | Charged Radiance Emitter |
| `INSTANTCRASH` | Baron weapon |
| `IAMAWIMPFORTHIS` | +100 ammo for the current weapon |
| `WWBEWARE` | 500 silver bullets (werewolves) |
| `VAMPBEWARE` | 500 lithium bullets (vampires) |
| `DEMONBEWARE` | 500 mercury bullets (demons) |
| `FLAMEONASTICK` | Toggle flaming bolts (crossbow must be equipped) |

## Items

| Code | Effect |
|---|---|
| `SKELETONKEY` | Skeleton key |
| `THEDOGFARTED` | Gas mask |
| `ICANSEE` | Night vision goggles |
| `RECHARGE` | Recharge flashlight |

## Weather and Visuals

| Code | Effect |
|---|---|
| `THUNDERSTORM` | Force a thunderstorm |
| `SNOWSTORM` | Force a snowstorm |
| `BIGHEAD` | Big head and chest mode, with oversized hat (stacks if repeated) |
| `OLDHAT` | Switch to the old hat model |
| `T2000` | Chrome / liquid metal rendering |
| `NOD3D` | Toggle 3D scene rendering (the scene disappears) |

## Difficulty

These write to `system\nocturne.ini`.

| Code | Puzzles | Combat |
|---|---|---|
| `ISUCK` | Easy | Easy |
| `COMBATISSCARY` | Hard | Easy |
| `PUZZLESARESCARY` | Easy | Hard |
| `IRULE` | Hard | Hard |

## Developer Codes

| Code | Effect |
|---|---|
| `NOLOCK` | FPS benchmark: enter once to start, again to show the average |
| `ITISDARKNOW` | Unlock the debug codes below (shows "Buy Nocturne today!") |

### Requires `ITISDARKNOW`

| Code | Effect |
|---|---|
| `PROFILE` | Cycle profiler display (0 → 1 → 2) |
| `EVENT` | Toggle on-screen event list |
| `SCRIPT` | Toggle script debugger |
| `MEMORY` | Toggle memory diagnostics |
| `COLLISION` | Toggle collision wireframes |
| `GONEAWHILE` | Toggle geometry debug |
| `SFXDEBUG` | Toggle active sound list |
| `STEP` | Toggle single step mode |
| `TIME` | Set time speed (0.01 - 4.0) |
| `MOVIE` | Set up frame recording (**Ctrl+V** to start) |
| `BLANK` | Clear the screen buffer to magenta |
| `DARK` | Clear camera filter / screen effects |
| `RAISE` | Raise a game event (or **Ctrl+R**) |

## Easter Egg

Use `RAISE` and enter the event name `headOfHorror`. The message "The horror has been unleashed." appears, and the moon on the main menu becomes a developer's head. It resets after the main menu has loaded once.
