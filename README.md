# Token Radar — the best token launch radar

[![Token Launch Radar](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01)
[![Rank](https://make.fun/badge/token-radar-01/lixue-007/makefun-token-radar-01/rank.svg)](https://make.fun/bounty/token-radar-01)
[![Reward](https://make.fun/badge/token-radar-01/lixue-007/makefun-token-radar-01/reward.svg)](https://make.fun/bounty/token-radar-01)

An entry for make.fun's **Build the best token launch radar** bounty
($1,325 in USDC, 10 places). It reads a sealed snapshot of every protocol
DefiLlama tracks, ranks the ones with no token yet by what their launch would
be worth, and hands the reader a web dashboard: the board, a detail view for
each protocol, and the steps to farm it.

## The model (radar-2)

Implied value follows only from the snapshot's own figures, and the base
multiple is derived from the snapshot itself — not a constant. It is the
median market-cap-to-TVL ratio of the launched protocols in this same
snapshot: the market's own answer to what a launch is worth.

```
multiple   = median(mcap_usd / tvl_usd) over launched protocols, clamped to [0.05, 1.00]
implied    = round(tvl_usd x multiple
               x (1 + clamp(change_7d, -60, 120) / 100 x 0.5)
               x (0.6 + min(age_days, 1095) / 1095 x 0.4)
               x (1 + 0.02 x min(chains - 1, 5)))
```

- **TVL** sizes the protocol. **Seven-day growth** is momentum, clamped so one
  hot week cannot carry a row. **Age with no token** is maturity: a protocol
  that has run for years without issuing one has durable usage. **Chain
  breadth** adds up to 10% for protocols live on more chains.
- No protocol name is special-cased. The dashboard states the multiple, its
  sample size and its quartiles, and every detail view re-derives its row so
  the reader can check the arithmetic.

## The board

- Every protocol on the snapshot's watchlist (40 protocols with at least $50M
  of TVL and no token on record) is covered, plus every rankable pre-token
  protocol below the floor, by TVL — the early rows the radar exists to find.
- Live-token protocols are set aside in their own view with their market caps
  shown as facts, not a model.
- Each row carries a six-step farm plan, derived from the protocol's own
  record (category, chains, TVL, age, seven-day move), with what each step
  costs and how long it takes.

## Run it

Node.js 22.18 or later, standard library only, nothing to install:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input ../input/snapshot.json
```

That writes `board.json`, `data.js`, `dashboard/`, `screenshots/` and
`dossier.json` to `out/`. Open `out/dashboard/index.html` in a browser to
use the board. The program is deterministic: two runs write the same bytes.

## Layout

- `main.ts` — entrypoint: reads the snapshot, writes the board and the dossier.
- `lib/model.ts` — the radar-2 model, the farm plans and the board checks.
- `vendor/makefun-board.ts` — make.fun's dossier library, as the kit ships it.
- `dashboard/` — the static page (no network): `index.html`, `app.css`, `app.js`.
- `screenshots/` — the board, a protocol's detail view and a filtered view.
- `LICENSE` — MIT.

## Notes

- Implied values are this radar's model, not a price and not a prediction
  that a token will launch. A protocol that records no token may still have
  one its DefiLlama record does not carry.
- Snapshot: DefiLlama protocol index, fetched 2026-11-14. 758 protocols,
  40 on the watchlist.
