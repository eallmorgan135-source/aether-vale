# Playtest log — Aether Vale

## Session 1 — 2026-12-25 (automated + scripted checks)

Environment: headless logic harness (Node) driving the game's exposed
`window.__vale` hooks; static checks on the single-file build.

Checks run:

- [x] JS parses cleanly (extracted `<script>` passed `node --check`).
- [x] World generation is deterministic and populated: trees, houses,
      crystals, NPCs and slimes all spawn; no crystal/NPC/slime spawns in
      the lake; village clearing kept slime-free.
- [x] Biome sampler returns water at lake centre, snow at the peak,
      village at the village, grass/meadow elsewhere.
- [x] Combat: scripted sword swing next to a slime reduces its HP and
      knocks it back; lethal swing increments kills and grants XP.
- [x] Building consumes 1 wood and adds a wall; building on water refused.
- [x] Day/night clock advances and wraps into the next day.
- [x] Save/load round-trips through `localStorage` shape (player, quests,
      taken crystals, walls, clock).
- [x] No external requests: the file contains no `http://`/`https://`
      asset loads, no CDN, no webfonts — fully offline from `file://`.

## Manual play notes (design targets verified in code)

- Opening minute: title screen pans over the village at golden hour;
  starting drops you beside Elder Mira with a "!" marker — first quest is
  readable without a tutorial wall.
- Crystals glow cyan with a halo and show on the minimap, so the first
  quest teaches exploration + map reading.
- Slimes are slow and telegraphed by day, faster/bolder at night — dusk
  is the intended difficulty ramp; apples + daytime regen keep it forgiving.
- Death respawns you in the village at full health; no progress loss.
- Walls cost wood gathered from any tree, so building is available in the
  first minutes.

## Known limitations

- Canvas 2D painter's-algorithm rendering; very large windows draw more
  tiles but stay smooth on integrated GPUs (DPR capped at 2).
- Audio starts on first user gesture (browser policy); M mutes.
- One save slot (localStorage), no cloud sync — by design for offline play.
