# aether-vale

[![make.fun · best-open-world-game-20261224-0000](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/coulsonesq/aether-vale/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/coulsonesq/aether-vale/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)

# AETHER VALE · 以太谷

A polished, fully self-contained open-world survival/exploration game that runs in any modern browser. One HTML file, zero dependencies, zero network requests — just open it and play.

![Genre](https://img.shields.io/badge/genre-open--world%20survival-4c9448) ![Tech](https://img.shields.io/badge/tech-Canvas%202D%20%2B%20vanilla%20JS-e8b95d) ![Size](https://img.shields.io/badge/dependencies-none-2e6da8)

## How to run

- **Simplest:** double-click `game/index.html` — it opens in your browser and plays immediately.
- **Or serve it:** `python3 -m http.server 8000` in this folder, then visit `http://localhost:8000`.
- Works on desktop and mobile (touch joystick + buttons appear automatically on touch devices).
- Progress auto-saves to `localStorage`; use **Continue** on the title screen to resume.

## The world

Every new journey generates a fresh 92×92-tile open world from a seed using layered value noise (fBm):

- 🌲 **Forests** full of harvestable trees and berry/herb bushes
- 🏞️ **Lakes** with animated shorelines and sandy banks where ore washes up
- ⛰️ **Mountains and snow peaks** that block travel and yield stone
- 🏡 **A living village** — seven houses with lit windows at night, a central campfire, and four named NPCs who wander, chat, and remember what they've told you
- 🐇🦌 **Wildlife** — rabbits and deer that graze, flee from you, and can be hunted
- 🐺 **Wolves at night** — packs spawn in the dark, chase you down, but fear campfire light and torches

A full **day/night cycle** (5 minutes per day) drives dynamic darkness with radial light cut-outs around the player, campfires, torches, and village windows, plus warm additive fire glow, drifting tree canopies, water shimmer, particles, and floating resource text.

## Gameplay

1. **Gather** — chop trees for wood, mine rocks for stone, pick berries (heal) and herbs.
2. **Craft** — campfires (heal + repel wolves), a stone axe (2× harvest & damage), torches (bigger night vision), bandages.
3. **Quest** — a 5-step main quest line from the village elder guides you from your first log to surviving your first wolf night, with rewards at each step.
4. **Survive** — health and stamina management, sprinting, knockback combat, death and respawn at the village.
5. **Explore** — minimap with live markers (houses, fires, wolves, viewport), biome readout, and a world big enough to get pleasantly lost in.

## Controls

| Input | Action |
|---|---|
| `WASD` / Arrow keys | Move |
| `Shift` | Sprint (drains stamina) |
| `E` | Gather / talk / interact |
| `F` / `Space` | Attack |
| `C` | Crafting panel |
| `1`–`7` | Use hotbar item (eat berries, apply bandage…) |
| `P` / `Esc` | Pause |
| Touch | Virtual joystick + 攻击/互动 buttons |

## Technical highlights

- **Single file, original code** — all art is drawn procedurally with Canvas paths (no images), all sound is synthesized live with WebAudio (chops, pickups, crafting chimes, wolf howls, daytime birdsong), with a mute toggle.
- **Deterministic procedural generation** — seeded PRNG + fBm noise; the same seed always rebuilds the same world, which is how saves stay tiny.
- **Performance-conscious** — `requestAnimationFrame` with delta-time, viewport tile culling, y-sorted entity rendering, cached minimap terrain, and a reused offscreen canvas for the lighting pass; targets a smooth 60 fps.
- **Complete game feel** — animated title screen with a slow camera pan over the living world, glassmorphism HUD, quest tracker, hotbar, dialogue box, toasts, pause/death/help/crafting screens, responsive layout for phones.
- **Persistence** — autosave every 12 seconds and on exit; inventory, quests, day/time, campfires, and stats all restore.

## Tips

- Night falls around 18:45. Be near a campfire — or carrying a torch — before then.
- Berries are your early healing; herbs become bandages and torches.
- The elder's quest rewards are generous. Follow the tracker in the top-right.

*Built as a single-file browser game. No accounts, no tracking, no downloads — just the valley.*
