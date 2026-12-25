# ✦ Starfall Valley — An Open World Adventure

An original open-world browser game in **single HTML files**. No build step,
no dependencies, no network requests — fully offline. Two versions, same gameplay:

- `game/index.html` — version picker: auto-detects your device and offers
  big 电脑版 / 手机版 buttons.
- `game/pc.html` — PC version: 16:9 letterboxed canvas, WASD + mouse, no touch UI.
- `game/mobile.html` — mobile version: virtual joystick + attack/interact/dash buttons, portrait (9:16) and landscape layouts, safe-area aware.

HUD follows mobile-game conventions: avatar + HP/stamina top-left, an icon
row top-right (📜 quests / 🗺️ map / 🎒 backpack / ⚙️ settings). An
always-on objective bar under the avatar shows the current main objective in
one line with a rotating direction arrow and distance in meters (plus an
on-screen edge arrow and a light beacon at the target); tap it or 📜 for the
full quest panel. A skippable 4-line intro sets up the story, each landmark
has its own interact spot (well / lakeshore / tablet / old pine / altar)
with a distinct effect, shards/braziers/landmarks carry lore lines, and the
nearest interactable is ring-highlighted with a label.
Language （中文 / English / Español / 日本語， default 中文）, volume and
controls live inside ⚙️ settings; the choice is remembered and carried from
the picker into the game via `?lang=`. Start screen, quests, HUD, NPC
dialogue, toasts, map and buttons are fully translated in all 4 languages.

## The Story

Last night a star shattered over Starfall Valley, scattering 36 glowing shards
across meadows, a winding river, Moonmirror Lake, ancient ruins and a sunken
shrine. You are **Wren**, the valley's young keeper. Explore freely in any
order, help the villagers, and relight the four braziers before the valley
forgets the dawn.

## How to Play

| Input | Action |
|---|---|
| **W A S D** / Arrow keys | Move |
| **Shift** | Sprint (uses stamina) |
| **Space** | Dash |
| **Mouse click** / **J** | Swing your lantern staff |
| **E** | Talk to villagers / light braziers |
| **M** | Open the big map |
| **P** | Pause |

## What's in the World

- **A big open world** (3400 × 2600) with 5 named landmarks: Ember Village,
  Moonmirror Lake, Whispering Ruins, Old Pine Summit and the Sunken Shrine —
  connected by paths, a river with a wooden bridge, and ringed by mountains.
- **A 4-quest main story**: gather 8 star shards → discover all 5 landmarks →
  light the 4 braziers → return to Elder Mira. After the ending, free roam
  continues so you can hunt all 36 shards.
- **Full day/night cycle** (4 minutes per day) with dawn/dusk golden light,
  stars, fireflies, glowing windows and lantern light pools at night.
- **Collection**: 36 star shards and healing herbs scattered off the paths.
- **NPCs with dialogue**: Elder Mira, Finn the Fisher and Bram the Smith give
  hints and story.
- **Combat**: slimes guard the old places — swing your staff, dash away,
  manage hearts and stamina. Fainting sends you home, no game over.
- **HUD**: hearts, stamina, quest tracker, counters, in-game clock, a live
  minimap, and a full-screen map (M) showing landmarks and braziers.
- Living details: swaying trees, flowing river, chimney smoke, particles,
  screen shake, and y-sorted depth so you can walk behind trees and houses.

## Files

- `game/index.html` — the complete game (HTML + CSS + JS, ~35 KB)
- `screenshots/` — real screenshots captured from the running game
  (`day.png`, `lake.png`, `dusk.png`, `night.png`)

## Tech Notes

Pure Canvas 2D, deterministic seeded world generation (same valley every
run), no external assets or fonts. Demo scenes for screenshots are available
via `index.html?scene=day|lake|dusk|night|map`.

[![make.fun · best-open-world-game-20261224-0000](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/huangwanguo19970616-maker/starfall-valley/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/huangwanguo19970616-maker/starfall-valley/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
