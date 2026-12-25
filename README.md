# aether-vale

[![make.fun · best-open-world-game-20261224-0000](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/coulsonesq/aether-vale/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/coulsonesq/aether-vale/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)

# AETHER VALE · 以太谷 — 5 landmarks · 10 quests · rideable horses · 8 recipes

A polished, fully self-contained open-world survival/exploration game that runs in any modern browser. One HTML file, zero dependencies, zero network requests — just open it and play. Explore **5 named landmarks** across **5 regions**, ride **6 horses**, finish a **10-step main quest**, collect **5 aether crystals**, and craft **8 recipes**.

![Genre](https://img.shields.io/badge/genre-open--world%20survival-4c9448) ![Tech](https://img.shields.io/badge/tech-Canvas%202D%20%2B%20vanilla%20JS-e8b95d) ![Size](https://img.shields.io/badge/dependencies-none-2e6da8)

## How to run

- **Simplest:** double-click `game/index.html` — it opens in your browser and plays immediately.
- **Or serve it:** `python3 -m http.server 8000` in this folder, then visit `http://localhost:8000`.
- Works on desktop and mobile (touch joystick + buttons appear automatically on touch devices).
- Progress auto-saves to `localStorage`; use **Continue** on the title screen to resume.

## The world

Every new journey generates a fresh 92×92-tile open world from a seed using layered value noise (fBm), then places **5 named landmarks** and carves a **road network with lamps** connecting them to the village:

- 🗼 **望潮灯塔 (Tidewatch Lighthouse)** — red-white tower on the lake shore, rotating light beam at night
- 🌾 **麦浪风车 (Wheatwave Windmill)** — turning sails over the grassland
- 🏯 **听松古塔 (Pinewhisper Pagoda)** — four-tier tower deep in the pine forest, banner flying
- 🏛️ **白曜神殿 (Whiteglow Temple)** — columned temple on a shaped snowfield
- ⛩️ **湖心水榭 (Lakeside Pavilion)** — double-roofed pavilion by the water
- 💎 Each landmark guards an **aether crystal** on a stone pedestal — collect all 5
- 🐴 **6 rideable horses** (village stable + wild grassland horses) — mount with `E`, ride at 2× speed
- 🌲 **3 tree species** (pine / birch / oak), animated lake foam, cloud shadows, birds, fireflies, dawn/dusk tinting
- 🏡 **A living village** — seven houses with chimney smoke and lit windows, central campfire, four named NPCs
- 🐇🦌 **Wildlife** and 🐺 **wolves at night** that fear campfire light, torches, and the aether lantern

A full **day/night cycle** (5 minutes per day) drives dynamic darkness with radial light cut-outs around the player, campfires, road lamps, landmarks, and village windows.

## Gameplay

1. **Gather** — chop trees for wood, mine rocks for stone, pick berries (heal) and herbs.
2. **Craft 8 recipes** — campfire, stone axe, torch, bandage, stone sword, aether lantern, valley feast, travel tent.
3. **Quest ×10** — gather → campfire → forage → villagers → ride a horse → landmark pilgrimage → aether crystals → five regions → crafting → guardian night, with rewards each step and a live direction/distance guide.
4. **Ride** — mount horses to cross the valley along lamp-lit roads between landmarks.
5. **Survive** — health/stamina, sprinting, knockback combat, death and respawn at the village.
6. **Explore** — minimap with road network, landmark diamonds, crystal markers, horses, wolves, and a pulsing quest target.

## Controls

| Input | Action |
|---|---|
| `WASD` / Arrow keys | Move |
| `Shift` | Sprint (drains stamina) |
| `E` | Gather / talk / mount & dismount / collect crystal |
| `F` / `Space` | Attack |
| `C` | Crafting panel |
| `1`–`9` | Use hotbar item (eat berries, apply bandage…) |
| `P` / `Esc` | Pause |
| Touch | Virtual joystick + 攻击/互动 buttons |

## Technical highlights

- **Single file, original code** — all art is drawn procedurally with Canvas paths (no images), all sound is synthesized live with WebAudio (chops, pickups, crafting chimes, wolf howls, daytime birdsong), with a mute toggle.
- **Deterministic procedural generation** — seeded PRNG + fBm noise; the same seed always rebuilds the same world, which is how saves stay tiny.
- **Performance-conscious** — `requestAnimationFrame` with delta-time, viewport tile culling, y-sorted entity rendering, cached minimap terrain, and a reused offscreen canvas for the lighting pass; targets a smooth 60 fps.
- **Complete game feel** — animated title screen panning over the living world, glassmorphism HUD, quest tracker with compass guide, 10-slot hotbar, dialogue, toasts, pause/death/help/crafting screens, responsive phone layout, zoomed-out camera for true open-world vistas.
- **Persistence** — autosave every 12 seconds and on exit; inventory, quests, day/time, campfires, and stats all restore.

## Tips

- Night falls around 18:45. Be near a campfire — or carrying a torch — before then.
- Berries are your early healing; herbs become bandages and torches.
- The elder's quest rewards are generous. Follow the tracker in the top-right.

*Built as a single-file browser game. No accounts, no tracking, no downloads — just the valley.*
