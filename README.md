# Aether Vale — an open-world tale

[![make.fun · best-open-world-game-20261224-0000](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000) [![rank](https://make.fun/badge/best-open-world-game-20261224-0000/eallmorgan135-source/aether-vale/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000) [![reward](https://make.fun/badge/best-open-world-game-20261224-0000/eallmorgan135-source/aether-vale/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)

A complete, offline, zero-dependency open-world game in a single HTML file.
No build step, no CDN, no network calls — open `index.html` in any modern
browser and play.

![Village at golden hour](screenshots/01-village-golden-hour.png)
![Mirror lake at dawn](screenshots/02-mirror-lake-dawn.png)
![Crystal wilds](screenshots/03-crystal-wilds.png)
![Night fireflies](screenshots/04-night-fireflies.png)

## The world

A 4200×4200 living valley, procedurally seeded (deterministic — every player
gets the same vale):

- **Biomes** — pine forests, apple meadows, a mirror lake with a sandy shore,
  snow-capped peak, rocky highlands, and a chimney-smoke village.
- **Day/night cycle** — a full day in ~11 minutes: dawn gold, noon blue,
  dusk ember, starfield nights with fireflies, lit cottage windows and a
  lantern glow around the hero. Slimes grow bolder after dark.
- **Villagers & quests** — Elder Mira (gather 5 aether crystals), Bram the
  woodcutter (defeat 6 slimes), Lina the fisher (gather 4 apples), with
  dialogue, quest tracker and map markers.
- **Collect** — 26 glowing aether crystals, apples and wood from trees.
- **Combat** — sword swings with arc effects, knockback, slime AI that
  chases and hops, health, XP and levels.
- **Build** — place wooden walls anywhere on land (1 wood each) to raise
  your own fort.
- **Save** — progress auto-saves to `localStorage` (position, inventory,
  quests, crystals, walls, day/clock); press **P** to save manually.
- **Minimap** — live cartography with crystals, villagers and hero marker.
- **Sound** — tiny WebAudio synth for pickups, hits, building and quests
  (no audio assets). **M** to mute.
- **Touch** — drag to move, on-screen ⚔ / E buttons on coarse pointers.

## Controls

| Input | Action |
|---|---|
| WASD / Arrow keys | Move |
| Shift | Sprint |
| Space / Click | Sword attack |
| E | Talk / gather from trees |
| B | Build wall (1 wood) |
| F | Eat apple (+35 HP) |
| P | Save |
| M | Mute |

## Run it

```sh
# option 1: just open the file
open index.html            # macOS   (xdg-open on Linux, start on Windows)

# option 2: serve it
python3 -m http.server 8000
# then visit http://localhost:8000
```

Works fully offline from `file://`. All art is drawn procedurally on
Canvas 2D at runtime — there are no image, font or library assets to vendor.

## Structure

```
index.html          the whole game (HTML + CSS + JS, ~700 lines)
README.md           this file
LICENSE             MIT
PLAYTEST.md         playtest log
screenshots/        4 showcase scenes
```

## License

MIT — see [LICENSE](LICENSE).
