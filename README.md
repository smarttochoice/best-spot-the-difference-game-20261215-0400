[![make.fun · best-spot-the-difference-game-20261215-0400](https://make.fun/badge/best-spot-the-difference-game-20261215-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/smarttochoice/best-spot-the-difference-game-20261215-0400/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/smarttochoice/best-spot-the-difference-game-20261215-0400/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)

# MIRRORLIGHT ATELIER — the right picture is the left one hour later: 36 levels, 12 painted scenes, 288 time-made differences, 60 medals, 4 modes

A spot-the-difference game with one world rule: **the right picture is the left
picture one hour later.** Every difference is something time did — candles burn
lower, the tide comes in, tea goes cold, cats relocate, clocks agree briefly,
the lighthouse beam sweeps round. The sun and moon travel between the two
frames; the light deepens; what you hunt is the hour itself.

![MIRRORLIGHT ATELIER — Harbour at Dawn, NOW vs +1 HOUR, 4 found and 4 to go](screenshots/1-cover.jpg)

**288 differences across 36 levels in 12 painted scenes, 60 medals, 4 modes.**
Two near-identical pictures side by side, gold rings on every change you have
found, a counter that always says how many are left.

![The Atelier Wall — 12 scenes, three hours each](screenshots/2-wall.jpg)

## Content
- **36 levels** — 12 painted scenes (Harbour at Dawn, Lantern Market, Glasshouse,
  Old Library, Night Train, Bakery Window, Lighthouse Cove, Observatory Roof,
  Garden Tea, Clockmaker's Shop, Aquarium Hall, Festival Street) × 3 hours each
- **288 differences** — 5 + 8 + 11 per scene, in 8 kinds: vanished, appeared,
  changed colour, moved, grew or shrank, turned around, changed its pattern,
  tells a new time
- **4 modes** — Campaign (Atelier Wall map, 108 stars), Daily Twin (today's pair),
  Blitz 90s (chain scenes against the clock), Zen (no clock)
- **60 medals**, combo scoring, 3 hints per level (pulse ring), magnifier lens,
  mistake penalty, pause, WebAudio chimes, saved stars/medals

## Play
Static files, no build step, no network. Serve `game/` with any static server
(`node serve.ts`, then http://localhost:8080) and open it in desktop Chrome.
Click either picture to mark a difference. Keyboard: arrows move the reticle,
Tab switches picture, Enter marks, H hint, M lens, P pause, A medal album.

Entry for make.fun `best-spot-the-difference-game-20261215-0400`.
`main.ts` (Node 22) copies `game/` + `screenshots/` to `/output` and writes the
judge dossier. Screenshots are real renders staged with `?shot=cover|map|blitz|win`.
