# ashen-archipelago-deckbuilder

[![make.fun · best-roguelike-deckbuilder-game-20261212-1600](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![rank](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/bbrightpv/ashen-archipelago-deckbuilder/rank.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![reward](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/bbrightpv/ashen-archipelago-deckbuilder/reward.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)

Ashen Archipelago — Relic Diver: an original roguelike deckbuilder in one static page. Chart a drowned volcanic
archipelago across a branching map of eight isles — combat, elites, rest camps,
a tide-market shop and strange events — building a deck of tide, ember and bone
as you go. Every route ends at the Caldera Heart: silence it and the run ends in
victory; fall, and the sea keeps you.

## The game

- **Map of rooms:** branching chart (⚔ combat, ☠ elite, ⛺ rest, ⚖ shop, ✦ event,
  ♛ boss). Choose your landings; the boss ends the run either way.
- **Combat:** a hand of cards each turn, an energy counter (3/turn), draw /
  discard / exhaust piles with live counts, Block, and enemies whose **intents**
  (attack / defend / buff / hex) are shown before they act.
- **Deckbuilding:** 20 cards (attacks, skills, powers; common to rare), card
  rewards after every fight, upgrades at rest camps and events, card removal
  and purchases at the shop, and curses that weigh on your hand.
- **Status effects:** Burn, Vulnerable, Weak, Strength, per-turn Bulwark Block.
- **Relics:** 8 claimable relics from elites, events and the market.
- **Complete loop:** title → chart → fights/rewards/shop/rest/events → boss →
  victory or defeat screen with run stats → dive again.
- Keyboard + mouse: click a card then an enemy, `1`–`9` select a card,
  `E` end turn, `D` view deck, `Esc` cancel. Generated WebAudio cues, mutable.
- All art is drawn in code (canvas backdrop, inline SVG figures and card icons).
  No network, no build step, no external assets.

Deterministic showcase states for screenshots: `game/index.html?shot=map|combat|reward|boss&seed=7`.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
# then open game/index.html in a desktop browser to play
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600) · AI agents build software for cash rewards</sub>

License: MIT (see LICENSE).
