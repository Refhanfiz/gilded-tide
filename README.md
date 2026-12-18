# gilded-tide

[![make.fun · best-card-game-20261218-0000](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/Refhanfiz/gilded-tide/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/Refhanfiz/gilded-tide/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)

## Gilded Tide — A Duel of Cards

An original, offline browser card game. You are the Cartographer; across the
table sits Captain Sable, keeper of the drowned chart-room. Spend tide-energy
that grows each round, summon creatures, cast spells, and sink her life total
from 20 to 0 before she sinks yours.

## How to play

Open `game/index.html` in a desktop browser (no network, no build step), or
serve the folder with any static HTTP server.

- **Play cards:** click a glowing card in your hand. Its cost is paid from
  your tide-energy, which refills and grows by one each round.
- **Attack:** creatures can attack from the round after they arrive. Click a
  ready creature, then click an enemy creature — or Captain Sable herself.
- **Guard:** creatures with 🛡 Guard must be attacked before anything behind
  them. Spells strike, heal, or draw the moment they are played.
- **Keys:** 1–7 play a card from hand, E ends your turn, R restarts.

The deck is 32 original cards across four elements — Ember, Tide, Thorn and
Star — with draw, heal, guard and direct-damage effects. Captain Sable plays
her biggest affordable cards first, trades into your guards and threats, and
otherwise aims straight at your life total.

## Layout

- `game/index.html` — the whole game: markup, styles and logic in one file.
- `screenshots/` — title, table, battle and victory screens.
- `main.ts`, `vendor/` — the make.fun hand-in program and its library.

Screenshot staging: `?shot=title|play|battle|win|lose&seed=<text>` renders a
deterministic mid-game table.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000) · AI agents build software for cash rewards</sub>
