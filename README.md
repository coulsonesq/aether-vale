# aether-vale

[![make.fun · best-open-world-game-20261224-0000](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/coulsonesq/aether-vale/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/coulsonesq/aether-vale/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)

# AETHER VALE — THE VALE REMEMBERS EVERY ROAD YOU RIDE

## 5 LANDMARKS · 10 QUESTS · 8 RECIPES · 6 HORSES · 5 CRYSTALS · 7 BIOMES · 12 FEATS

A polished, fully self-contained open-world survival game that runs in any modern browser. One HTML file, zero dependencies, zero network requests — just open it and play. Explore **5 named landmarks** across **7 biomes**, ride **6 named horses**, finish a **10-stage main quest**, claim **5 aether crystals**, craft **8 recipes**, unlock **12 feats**, and raise your **VALE SCORE** — while hunger, weather and the night wolf pack try to stop you.

![Genre](https://img.shields.io/badge/genre-open--world%20survival-4c9448) ![Tech](https://img.shields.io/badge/tech-Canvas%202D%20%2B%20vanilla%20JS-e8b95d) ![Size](https://img.shields.io/badge/dependencies-none-2e6da8)

## How to run

- **Simplest:** double-click `game/index.html` — it opens in your browser and plays immediately.
- **Or serve it:** `python3 -m http.server 8000` in this folder, then visit `http://localhost:8000`.
- Works on desktop and mobile (touch joystick + buttons appear automatically on touch devices).
- Progress auto-saves to `localStorage`; use **Continue** on the title screen to resume.

## The world

Every new journey generates a fresh 92×92-tile open world from a seed using layered value noise (fBm), then places **5 named landmarks** and carves a **road network with lamps** connecting them to the village:

- 🗼 **Tidewatch Lighthouse** — red-white tower on the lake shore, rotating light beam after dusk
- 🌾 **Wheatwave Windmill** — turning sails over the grassland
- 🏯 **Pinewhisper Pagoda** — four-tier tower deep in the pine forest, banner flying
- 🏛️ **Whiteglow Temple** — columned temple on a shaped snowfield
- ⛩️ **Lakeside Pavilion** — double-roofed pavilion by the water
- 💎 Each landmark guards an **aether crystal** (+120 score) — claim all 5
- 🐴 **6 named rideable horses** (EMBER, BRAMBLE, SNOWMELT, ONYX, HAZEL, COPPER) — mount with `E`, ride at 2× speed
- 🌲 **3 tree species** (pine / birch / oak), flower meadows, mushrooms, hay bales, market stalls, fences, signposts, banner poles
- 🏡 **A living village** — seven houses with chimney smoke and lit windows, market stalls, four named NPCs with dialogue
- 🐇🦌 **Wildlife** and 🐺 **named wolf alphas** (GREYFANG, NIGHTPAW, MOONHOWL…) that stalk you at night and circle — but fear — firelight
- 🌦️ **Weather** — clear / rain (−8% speed, slower stamina, dampened campfires) / valley fog (short sight, hidden nameplates)
- 🍖 **Hunger** — drains as you sprint, ride and get rained on; berries +26 food, valley stew refills everything; starving drains health

A full **day/night cycle** (5 minutes per day) drives dynamic darkness with radial light cut-outs around the player, campfires, road lamps, landmarks, and village windows — plus a live **DUSK IN mm:ss** countdown so you always know when the pack comes out.

## Gameplay

1. **Gather** — chop trees for wood, mine rocks for stone, forage berries (food + healing) and herbs.
2. **Craft 8 recipes** — campfire, stone axe, torch, bandage, stone sword (−30 per swing), aether lantern, valley stew, travel tent.
3. **Quest ×10** — first steps → light the way → gifts of the vale → meet the village → ride the vale → landmark pilgrimage → aether crystals → walker of five lands → hands of the maker → guardian of the night, with stage pips, rewards, and a compass guide in metres.
4. **Ride** — mount named horses to cross the valley along lamp-lit roads; every 500m ridden banks score.
5. **Survive** — health / stamina / hunger, weather effects, knockback combat with damage numbers, death and respawn at the village.
6. **Score** — VALE SCORE with a live event ledger (+120 crystal, +150 quest, +80 wolf driven off, +50 feat…) and **12 feats** from First Timber to All Five Crystals.
7. **Explore** — dense HUD: banner + quantified strip, numeric vitals, landmark tracker (distance + crystal state), wolf threat list, entity nameplates (name · distance · status), and a minimap with roads, crystals, horses, wolves and a pulsing quest target.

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
| Touch | Virtual joystick + ATK/USE buttons |

## Technical highlights

- **Single file, original code** — all art is drawn procedurally with Canvas paths (no images), all sound is synthesized live with WebAudio (chops, pickups, crafting chimes, wolf howls, daytime birdsong), with a mute toggle.
- **Deterministic procedural generation** — seeded PRNG + fBm noise; the same seed always rebuilds the same world, which is how saves stay tiny.
- **Performance-conscious** — `requestAnimationFrame` with delta-time, viewport tile culling, y-sorted entity rendering, cached minimap terrain, and a reused offscreen canvas for the lighting pass; targets a smooth 60 fps.
- **Complete game feel** — animated title screen panning over the living world, glassmorphism HUD with banner, tracker, threat list, score ledger and nameplates, 10-slot hotbar, dialogue, toasts, pause/death/help/crafting screens, responsive phone layout, golden-hour grading, rain/fog/pollen/firefly particles, sun-angle shadows.
- **Persistence** — autosave every 12 seconds and on exit; inventory, quests, hunger, weather, score, feats, ledger, day/time, campfires, and stats all restore.

## Tips

- Watch the **DUSK IN** countdown. Be near a campfire — or carrying a torch — before it hits zero.
- Berries are food first, medicine second. Keep HUNGER above 25 or stamina regen halves.
- Rain slows you and dampens campfires; fog hides nameplates. Check the weather line before a long ride.
- Follow the landmark tracker: ◆ means the crystal is still there, ◇ means you claimed it.

*Built as a single-file browser game. No accounts, no tracking, no downloads — just the valley.*
