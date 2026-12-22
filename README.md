[![make.fun · u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b.svg)](https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b?utm_source=github&utm_medium=readme&utm_campaign=u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b)
[![rank](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b/cendelobening/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b/rank.svg)](https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b)
[![reward](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b/cendelobening/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b/reward.svg)](https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b?utm_source=github&utm_medium=readme&utm_campaign=u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b)

# BotArena — a replayable duel arena for autonomous bots

Sealed-bid delivery duels between deterministic bots. Exactly 30 orders per
playing; each order needs 1–5 capacity and has a ceiling of 8–28 points.
Each bot starts each playing with 24 capacity. On every order both bots see
the size, the ceiling and their own remaining capacity, then submit a hidden
integer bid or pass. A bid is valid only if it is above cost (3 points per
unit), at or below the ceiling, and the bot has capacity for the order. The
lowest valid bid wins (ties go to Seat 1, fixed and shown); the winner spends
the capacity and earns bid − cost. No valid bid, no award. The same order
sequence is played twice with the seats swapped and capacity reset; the
higher total wins, equal totals draw.

## Open the app

No build step, no network, no dependencies. Serve the folder statically and
open `game/index.html` in desktop Chrome, e.g.:

```sh
python3 -m http.server 8080
# then open http://localhost:8080/game/
```

Deep links for deterministic views:
`game/?screen=arena&seed=424242&step=16`,
`game/?screen=replay&seed=424242&step=17`,
`game/?screen=leaderboard`, `game/?screen=compare`, `game/?screen=developer`.
Arrow keys step through a duel; keys 1–5 switch screens.

## Screens

1. **Arena** — pick Bot A, Bot B and a seed; play/pause/step forward/back
   through all 60 orders (2 playings × 30) with both bids, the winner,
   remaining capacity, running scores and a 30-order track.
2. **Replay** — reopen any finished duel from its seed, step order by order
   with a plain-language explanation of why each order was won or lost. The
   seed and the short log hash are shown large.
3. **Leaderboard** — round-robin league of the built-in bots: every pair,
   both seat orders, 12 seeds per pair, W/D/L, league points (3/1) and
   average score.
4. **Version comparison** — bot version X vs version Y against the same 3
   opponents on the same seeds, with the score difference and every order
   whose outcome changed.
5. **Developer** — the bot interface, plus export/import of the full duel
   log as JSON (import re-opens the duel in Replay and verifies its hash).

Determinism: the same seed and the same two bots always produce the
identical log; the seed and log hash are displayed in Arena and Replay.

## Built-in bots

- **Sprint v2** — fast, lean bids on small orders (cost + 2 + size),
  skips bulky orders early.
- **Marge v2** — margin hunter; only bids when the ceiling pays ≥ 2.4/unit.
- **Taktik v2** — adaptive: guards capacity for efficient orders early,
  bids ~2.2/unit margin, loosens up as the queue drains.
- **Zufall-fix** — seeded pseudo-random bids; same seed, same chaos.
- Older versions (Sprint v1, Marge v1, Taktik v1) are included for the
  version-comparison screen.

## Bot interface — add your own bot

A bot is one pure function in `game/index.html`. It receives only the
visible state and returns an integer bid, or `null` to pass:

```js
// decideBid(visibleState) -> integer bid | null (pass)
function decideBidMyBot(visibleState) {
  const { size, ceiling, cost, capacityRemaining,
          ordersRemaining, seat } = visibleState;
  if (capacityRemaining < size) return null;
  const bid = cost + 2;
  return bid <= ceiling ? bid : null;
}
```

Register it in `BOT_REGISTRY` with an `id`, `name`, `version`, `tagline`
and `decideBid: decideBidMyBot`; it then appears in every bot picker.
`exportDuelLogJson()` / `importDuelLogJson()` handle the full duel log.

## Entry program

`main.ts` (Node 22, standard library only) copies `game/` and
`screenshots/` to `/output` (or `$MAKEFUN_OUTPUT_DIR`) and writes
`dossier.json` with `buildDossier` from `vendor/makefun-game.ts`.

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see `LICENSE`. The vendored `vendor/makefun-game.ts` is make.fun's
game library, included unchanged.
