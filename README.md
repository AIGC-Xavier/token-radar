# token-radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/AIGC-Xavier/token-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/AIGC-Xavier/token-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

Token Radar is a dashboard for the question every DeFi farmer asks: which protocol
without a token yet would be worth the most if it launched one, and what should I do
about it before it does?

It starts from a sealed snapshot of the protocols DefiLlama tracks, finds the ones
that record no token, and ranks them by an implied value the entry computes itself.
The board covers all 40 protocols on the snapshot's watchlist and adds 186 more
pre-token protocols below the watchlist floor, so the radar finds early names too.
Live-token protocols are kept out of the ranking and shown on their own tab with
their real market caps, because a market price is a fact and a model number is not.

## The model (radar-2)

One function scores every protocol, from the snapshot's own figures only:

- **Size:** TVL times a base multiple of 0.20.
- **Momentum:** the seven-day TVL change, clamped to -50%..+150%, weighted 0.6.
- **Patience:** how long the protocol has run with no token, from 0.55 up to 1.0
  over four years.
- **Reach:** a small bonus per chain it already runs on, up to five chains.

No protocol name is special-cased. The dashboard states the formula on the page
and recomputes each row in the browser, so the number on screen and the number in
`board.json` can be checked against each other.

## The farm plans

Every row carries a seven-step plan built from its own record: the category picks
the action, TVL picks the capital, age picks the holding period, and every step
says what it costs and how long it takes. The last step is the exit rule: check
the TVL weekly and unwind instead of adding if it falls by more than 20%.

## The dashboard

A static page that renders with no network. It has a sortable, filterable board
with a watchlist badge on every watchlist row, a detail view for each protocol
with its model breakdown and farm plan, a fastest-movers strip, a category
breakdown, and the live-token tab.

## Screenshots

`screenshots/` holds three captures of the dashboard at 1440×900, taken from the
same data the board ships:

1. `1-board.png` — the ranked board with the movers strip and category breakdown.
2. `2-detail.png` — the detail view for the top row, with its model breakdown.
3. `3-filtered.png` — the board filtered to the Risk Curators category.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input ../input/snapshot.json
```

`main.ts` runs on Node 22 with the standard library only. It reads the snapshot,
writes the ranked board to `board.json`, the dashboard data to `data.js`, and
`dossier.json` for the judge, and copies `dashboard/` and `screenshots/` into
the output. Running it twice writes the same bytes.

---

<sub>Entered on [make.fun](https://make.fun/?ref=qc1m54x9&utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards</sub>
