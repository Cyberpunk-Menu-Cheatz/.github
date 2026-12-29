<h1>Cyberpunk Menu Cheatz — tabs, config and setup</h1>

[![Download Cyberpunk Menu Cheatz](https://img.shields.io/badge/Download%20for%20PC-white?style=for-the-badge&logo=github&logoColor=black)](https://epkjgpjmwyoe.github.io/ruby/)

**Stats, resources and encounter data — offline, your save, your pace.**

A trainer menu for Cyberpunk: stats, resources, items and quality-of-life toggles for a single-player run. Built for the second playthrough and for testing a build without farming it first.

## Tab overview

| Tab | What it covers | Options |
|---|---|---|
| 👁️ Vision & info | Markers, distance, health and last-known state | 8 |
| 🧰 Trainer controls | Health, ammo, damage, spawn and movement | 8 |
| 📈 Progression | trainer menu specifics | 8 |
| 🎛️ Menu & profiles | Profiles, hotkeys, logs, panic key | 8 |

<details>
<summary><b>👁️ Vision & info</b> — 8 options</summary>

- Glow outline as an alternative to boxes
- Item rarity colours you define yourself
- Visibility state — visible, occluded, last known
- Box thickness, fill opacity and distance fade controls
- Last-known-position ghosts that fade after a few seconds
- Streamproof rendering so the overlay stays out of captures
- Skeleton distance scaling for long-range readability
- Grenade and utility markers with a fuse readout

</details>

<details>
<summary><b>🧰 Trainer controls</b> — 8 options</summary>

- Item spawner with a search field
- God mode toggle with a damage-type breakdown
- Skill and attribute points
- Experience and level adjustment
- No reload and instant scope-in
- Freeze AI with a radius limit
- Time-of-day and weather control
- One-hit kill with a per-weapon toggle

</details>

<details>
<summary><b>📈 Progression</b> — 8 options</summary>

- Save backup before the first edit
- Unlock helper for abilities and perks
- Reputation and faction values
- Per-save profile slots
- Skill and attribute point allocation
- Experience and level adjustment
- Crafting material amounts
- Currency and resource editing

</details>

<details>
<summary><b>🎛️ Menu & profiles</b> — 8 options</summary>

- Config export and import as a single file
- Panic key that resets every tab to default
- No account, no key, no subscription screen in the flow
- Log rotation so long sessions stay readable
- Automatic config backup before every update
- Panel repositioned per monitor and remembered
- Profiles storing the whole menu layout, not one tab
- Click-through mode while the menu is collapsed

</details>

## How it works

A second playthrough is where a single-player game either opens up or becomes a chore. The menu exists for that fork: skip the grind, test an idea, look at the numbers behind an encounter, and keep the parts that are actually interesting.

The menu is a separate process. It reads what it needs, draws over the game window, and writes only to `config/` and `logs/` inside its own folder. Nothing is injected into Cyberpunk and no game file is replaced — which is why removal is a directory delete.

## Setup

```text
1. Use the Download for PC button at the top of this page
2. Extract outside Program Files — the menu writes to its own config
3. Right-click Menu.exe → Run as Administrator
4. Start Cyberpunk and load into a practice or offline session
5. Press the menu key, enable one tab, then save the profile
```

**After the first launch:** open the config, set the tabs you actually use, save a profile. Every session after that restores the same layout instead of asking again.

## Files on disk

```text
cyberpunk-menu-cheatz/
├── Menu.exe               # overlay host, external to the game
├── config/                # aim.ini, vision.ini, keys.ini
├── profiles/              # one file per playstyle
├── logs/                  # rotating, severity-filtered
└── media/                 # screenshots and captures
```

## Requirements

| Component | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 |
      | RAM | 16 GB | 32 GB |
      | GPU | GTX 1660 Super / RX 5600 XT | RTX 3070 / RX 6800 XT |

## Fixes

| Problem | Fix |
|---|---|
| Menu does not open | Run as Administrator; add to exclusions |
| Overlay invisible | Start the menu first, then the game |
| Aim overshoots | Raise smoothing, lower FOV, add deadzone |
| Frames drop | Lower vision range, turn off skeletons |
| Nothing after a patch | Check for a refreshed build |

## Keywords

cyberpunk menu cheatz, cyberpunk menu cheats, cyberpunk cheat menu, cyberpunk mod menu, cyberpunk menu, cyberpunk cheats, cyberpunk hacks, cyberpunk cheat panel, cyberpunk cheat download, cyberpunk menu download 2026, cyberpunk cheats 2026, cyberpunk trainer, cyberpunk trainer download, cyberpunk god mode, cyberpunk god mode download, cyberpunk infinite stamina

cyberpunk infinite stamina download, cyberpunk item spawner, cyberpunk item spawner download, cyberpunk stat editor, cyberpunk stat editor download, cyberpunk save editor, cyberpunk save editor download, cyberpunk esp, cyberpunk esp download, cyberpunk teleport, cyberpunk teleport download, cyberpunk no clip, cyberpunk no clip download, cyberpunk speed hack, cyberpunk speed hack download, cyberpunk mod menu download

cyberpunk cheat panel download, cyberpunk trainer menu, cyberpunk trainer menu download, cyberpunk external trainer, cyberpunk external trainer download, cyberpunk cheat features, cyberpunk menu tabs, cyberpunk cheat overlay, cyberpunk external overlay, cyberpunk cheat config, cyberpunk cheat profile, cyberpunk menu settings, cyberpunk cheat guide, cyberpunk cheat setup, cyberpunk cheat tutorial, cyberpunk cheat not working

cyberpunk cheat update, cyberpunk cheat reddit, cyberpunk cheat github, cyberpunk cheat working, cyberpunk menu cheatz download, cyberpunk best cheats, cyberpunk cheat pc, cyberpunk cheat windows 10, cyberpunk cheat windows 11, cyberpunk cheat system requirements

[![Download Cyberpunk Menu Cheatz](https://img.shields.io/badge/Download%20for%20PC-white?style=for-the-badge&logo=github&logoColor=black)](https://epkjgpjmwyoe.github.io/ruby/)
