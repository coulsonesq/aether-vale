# aether-vale

[![make.fun · best-open-world-game-20261224-0000](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/coulsonesq/aether-vale/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/coulsonesq/aether-vale/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)

# AETHER VALE — EVERY CRYSTAL FORCES A CHOICE

## Bank, storm, or plant every crystal

![Aether Vale](screenshots/1-cover.jpg)

## 8,464 TILES · 5 LANDMARKS · 16 RACES · 48 MEDALS · 21 FEATS · 5 SEASONS · 5 DIRECTOR EVENTS

A polished, fully self-contained open-world survival game that runs in any modern browser. One HTML file, zero dependencies, zero network requests — just open it and play. Its signature mechanic is the **CRYSTAL CHOICE**: every landmark crystal forces a decision with visible odds — **bank it** for a guaranteed +120, **ride its storm** for 90 seconds at score ×3 and speed +40% while a frenzied wolf pack hunts you (survive for +300, fall and lose half your storm score), or **plant it** for +80, a permanent wolf-repelling beacon, and a village that visibly grows a new building. Every choice also **turns the season** — spring bloom, summer green, autumn maple, winter snow, aether aurora — repainting the whole vale.

![Genre](https://img.shields.io/badge/genre-open--world%20survival-4c9448) ![Tech](https://img.shields.io/badge/tech-Canvas%202D%20%2B%20vanilla%20JS-e8b95d) ![Size](https://img.shields.io/badge/dependencies-none-2e6da8)

## How to run

- **Simplest:** double-click `game/index.html` — it opens in your browser and plays immediately.
- **Or serve it:** `python3 -m http.server 8000` in this folder, then visit `http://localhost:8000`.
- Works on desktop and mobile (touch joystick + buttons appear automatically on touch devices).
- Progress auto-saves to `localStorage`; use **Continue** on the title screen to resume. Saves from earlier versions load cleanly — new systems default in.

## The signature systems

- 💎 **CRYSTAL CHOICE ×5** — press `E` at a landmark crystal, then `1` **BANK IT** (+120 guaranteed, zero risk), `2` **RIDE THE STORM** (90s countdown, score ×3, speed +40%, frenzy wolves + reinforcements, survive = +300, death = lose half the storm score), or `3` **PLANT IT** (+80, permanent beacon light-ring that repels wolves, village grows a house + market stall). The panel shows the odds; the HUD tracks your fates, beacons and storm countdown.
- 🐺 **The Alpha (night boss)** — shortly after nightfall a named boss (ASHMAW THE ALPHA and kin, 320 HP, ~2× wolf size) arrives with a top-of-screen boss bar. It stalks, then telegraphs a charge with a red ring + dashed lane ("CHARGE INCOMING — DODGE SIDEWAYS!"), charges for 22 damage, and ends winded — strike then for crit ×2. Slay it for **+500** and the **wolf-fang amulet** (+10% speed forever).
- 🏁 **16 road races · 48 medals** — checkered gates at the village and every landmark start multi-leg tours (e.g. VILLAGE → LIGHTHOUSE → WINDMILL) when ridden through mounted. Gold-beacon checkpoints, live race timer, S/A/B/C grades against par, best times saved, B=1 / A=2 / S=3 medals per route, plus the all-five-landmarks **Vale Grand Loop**.
- 🔥 **CHAIN ×1–×5** — gather, fight, ride distance and hit checkpoints without pausing to build links; every 3 links raise the score multiplier, idling decays it. Floaters and the HUD keep the chain visible; death breaks it.
- 🌸☀️🍁❄️🌌 **5 seasons** — each crystal choice advances spring → summer → autumn → winter → aether aurora: ground and canopy palettes, falling petals/pollen/leaves/snow/sparks, aurora ribbons, minimap colours, and a central season banner.
- 🦌 **Golden Stag event** — a rare glowing stag bolts across the vale for 45 seconds; touch it for **+200** and chain fuel. `Q` dash (stamina burst, speed trail) is how you catch it — and how you dodge the Alpha.
- 🌟 **VALE DIRECTOR event chain** — the world always has a next act: **Meteor Fall** (12 glowing aether shards scatter nearby, +40 each, gold minimap markers), **Wind of the Vale** (+25% tailwind — race now), **Market Day** (gathering pays double, berries regrow fast), **Aurora Blessing** (health + hunger regenerate under the sky-rivers), and **THE AETHER WYRM** — a sky serpent crosses the vale shedding 10 collectible scales (+60 each) under its moving ground shadow. Events rotate forever with countdowns in the HUD.
- 🦊 **Ember the fox** — a companion who trails you on foot and horseback, wags, and sniffs out berry bushes with a distance callout.
- ⚔️ **Combo + perfect dodge** — chained hits build COMBO ×N with a shockwave every 5th; dash (Q) through an incoming bite for a slow-motion **PERFECT DODGE** +40. Screen shake, attack lunge, cinematic letterbox bars in boss/storm fights.
- 🎼 **Generative music** — a live-synthesized WebAudio pad shifts chord by day / night / storm, under the synthesized SFX. God rays at dawn/dusk, shooting stars at night, cloud shadows and bird flocks by day.
- 🎨 **Painted sprite atlas** — original commercial-grade painterly art embedded in the single file: the emerald Aether Wyrm, hero, Ember the fox, horses, the Alpha wolf, lighthouse and temple landmarks, cottages, market stalls, seasonal trees and a dawn-valley panorama horizon and title backdrop. Vector silhouettes remain only as a loading fallback.
- 🎬 **Focus cinema mode** — the game opens in a restrained, film-graded frame: one focal subject, serif title, a thin health line and a single objective. Press `H` to reveal the full ledger HUD (tracker, threat list, quantified strip). Tilt-shift miniature bands and a muted western palette keep every screenshot a postcard.
- 🎬 **Drama banners** — storm start/survival, Alpha arrival/slaying, race start/finish, banking, planting and season turns all land as queued centre-screen announcements with the stakes spelled out.

## The world

Every new journey generates a fresh 92×92-tile open world from a seed using layered value noise (fBm), then places **5 named landmarks** and carves a **road network with lamps** connecting them to the village:

- 🗼 **Tidewatch Lighthouse** — red-white tower on the lake shore, rotating light beam after dusk
- 🌾 **Wheatwave Windmill** — turning sails over the grassland
- 🏯 **Pinewhisper Pagoda** — four-tier tower deep in the pine forest, banner flying
- 🏛️ **Whiteglow Temple** — columned temple on a shaped snowfield
- ⛩️ **Lakeside Pavilion** — double-roofed pavilion by the water
- 🐴 **6 named rideable horses** (EMBER, BRAMBLE, SNOWMELT, ONYX, HAZEL, COPPER) — mount with `E`, ride at 2× speed (storm + amulet stack on top)
- 🌲 **3 tree species** (pine / birch / oak) recoloured by season, flower meadows, mushrooms, hay bales, market stalls, fences, signposts, banner poles, race gates
- 🏡 **A living village** — seven houses (plus one per planted crystal) with chimney smoke and lit windows, market stalls, four named NPCs with dialogue
- 🐇🦌 **Wildlife** and 🐺 **named wolf alphas** (GREYFANG, NIGHTPAW, MOONHOWL…) that stalk you at night and circle — but fear — firelight and planted beacons
- 🌦️ **Weather** — clear / rain (−8% speed, slower stamina, dampened campfires) / valley fog (short sight, hidden nameplates); storm rides force driving rain
- 🍖 **Hunger** — drains as you sprint, ride and get rained on; berries +26 food, valley stew refills everything; starving drains health

A full **day/night cycle** (5 minutes per day) drives dynamic darkness with radial light cut-outs around the player, campfires, road lamps, landmarks, beacons and village windows — plus a live **DUSK IN mm:ss** countdown so you always know when the pack (and the Alpha) comes out.

## Gameplay

1. **Choose** — claim 5 crystals, pick 3 fates, turn 5 seasons. No two runs grow the same vale.
2. **Gather** — chop trees for wood, mine rocks for stone, forage berries (food + healing) and herbs.
3. **Craft 8 recipes** — campfire, stone axe, torch, bandage, stone sword (−30 per swing), aether lantern, valley stew, travel tent.
4. **Quest ×10** — first steps → light the way → gifts of the vale → meet the village → ride the vale → landmark pilgrimage → aether crystals → walker of five lands → hands of the maker → guardian of the night, with stage pips, rewards, and a compass guide in metres.
5. **Race** — 16 mounted road tours, checkpoint beacons, S/A/B grades, 48 medals, saved bests.
6. **Chain** — keep gathering/fighting/riding to hold CHAIN ×5; stack it with a storm ride for ×15 score events.
7. **Survive** — health / stamina / hunger, weather effects, knockback combat with damage numbers, the Alpha's telegraphed charge, death and respawn at the village.
8. **Score** — VALE SCORE with a live event ledger and **21 feats** from First Timber to Storm Rider, Alpha Slayer and Road Champion.
9. **Explore** — dense HUD: choice banner + bottom quantified strip (8,464 tiles · 5 landmarks · 16 races · 48 medals · 21 feats · 5 seasons · 5 director events), numeric vitals, season/fate/chain lines, boss bar, race timer, landmark tracker, wolf threat list, entity nameplates, and a minimap with roads, crystals, horses, wolves, boss, race target and quest marker.

## Controls

| Input | Action |
|---|---|
| `WASD` / Arrow keys | Move |
| `Shift` | Sprint (drains stamina) |
| `E` | Gather / talk / mount & dismount / open Crystal Choice |
| `1` / `2` / `3` | Crystal Choice: Bank / Ride the Storm / Plant (or click the card) |
| `F` / `Space` | Attack (crit ×2 on a winded Alpha) |
| `Q` | Dash — stamina speed burst (catch the Golden Stag, dodge charges) |
| `C` | Crafting panel |
| `1`–`9` | Use hotbar item (eat berries, apply bandage…) |
| Race gates | Ride through mounted to start the tour |
| `P` / `Esc` | Pause |
| Touch | Virtual joystick + ATK/USE buttons (choice cards are tappable) |

## Technical highlights

- **Single file, original code** — all art is drawn procedurally with Canvas paths (no images), all sound is synthesized live with WebAudio (chops, pickups, crafting chimes, wolf howls, daytime birdsong), with a mute toggle. Every system above was designed and implemented for this game.
- **Deterministic procedural generation** — seeded PRNG + fBm noise; the same seed always rebuilds the same world (landmarks, roads, race tours), which is how saves stay tiny.
- **Performance-conscious** — `requestAnimationFrame` with delta-time, viewport tile culling, y-sorted entity rendering, cached minimap terrain, and a reused offscreen canvas for the lighting pass; targets a smooth 60 fps.
- **Pseudo-3D depth rendering** — close hero-first camera, extruded south cliff faces on high ground, long sun-cast shadows, oversized hero/horse/boss sprites with a hero ground ring, foreground pine silhouettes and horizon haze for parallax, large-scale tonal drift so terrain never reads as a checkerboard.
- **Architecture** — one file by design (zero dependencies, offline), organised in bannered modules: PRNG/noise → worldgen → entities → player/combat → survival → quests/score/feats → crystal choice/seasons/chain/boss/races → Vale Director events/fox companion/combo → HUD → rendering → loop/boot. The full outline sits at the top of the script.
- **Complete game feel** — animated title screen panning over the living world, glassmorphism HUD with boss bar, race timer, drama banners, tracker, threat list, score ledger and nameplates, 10-slot hotbar, dialogue, toasts, pause/death/help/crafting/choice screens, responsive phone layout, golden-hour grading, seasonal particles, rain/fog/firefly/aurora effects, sun-angle shadows.
- **Persistence** — autosave every 12 seconds and on exit; inventory, quests, hunger, weather, score, feats, ledger, season, crystal fates, planted beacons and village growth, race bests/medals, amulet, shards/events/combo/dodge records, day/time, campfires and stats all restore. Pre-upgrade saves load with safe defaults.

## Tips

- The storm is the best score in the game — chain ×5 inside a storm pays ×15 — but bring a sword, a horse and full hunger. Fall, and half the storm score burns.
- Plant early crystals near roads you ride at night; beacons repel wolves forever and the village grows.
- Dodge the Alpha sideways when the red lane appears, then punish the winded window for crits.
- Race pars assume a clean mounted line through the gold beacons; the amulet and storm speed both count.
- Watch the **DUSK IN** countdown. Be near a campfire — or carrying a torch — before it hits zero.

*Built as a single-file browser game. No accounts, no tracking, no downloads — just the valley, and the choice.*
