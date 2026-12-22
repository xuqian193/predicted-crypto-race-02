# Northstar Steady Crypto

[![make.fun · predicted-crypto-race-02](https://make.fun/badge/predicted-crypto-race-02.svg)](https://make.fun/bounty/predicted-crypto-race-02?utm_source=github&utm_medium=readme&utm_campaign=predicted-crypto-race-02)
[![rank](https://make.fun/badge/predicted-crypto-race-02/xuqian193/predicted-crypto-race-02/rank.svg)](https://make.fun/bounty/predicted-crypto-race-02/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=predicted-crypto-race-02)
[![reward](https://make.fun/badge/predicted-crypto-race-02/xuqian193/predicted-crypto-race-02/reward.svg)](https://make.fun/bounty/predicted-crypto-race-02?utm_source=github&utm_medium=readme&utm_campaign=predicted-crypto-race-02)

A live paper-trading bot for the make.fun [predicted-crypto-race-02](https://make.fun/bounty/predicted-crypto-race-02)
bounty on predicted.gg, racing as **Northstar Steady Crypto**. BTC/ETH, trend-gated clips, 15% target gross.

## Why this shape

The race is scored by annualized MPPM(gamma = 10) over two splits. That measure
punishes dispersion *between* splits far more than path volatility inside one:
(+0.5%, -0.5%) scores below cash, while two steady +0.1% splits score well.
Fees are the other hard constraint (crypto fills cost 10 bps a side on
predicted.gg, so a round trip is 20 bps before spread). So this bot:

- sizes by equity volatility, not by bravado: 15% target gross, built in clips;
- trades rarely (clips are position-building, not churn);
- trims at +30 bp, locks at +50 bp, with a wide -80 bp disaster stop (split 1 is
  already banked at 0, so a tight stop would only lock in a sub-par split);
- is flat before the window closes, so no uncounted tail risk;
- tags every race order `mf1.<commit8>.<n>` and binds via PREDICTED.json.

## Layout

- `main.ts` — sandbox entrypoint: copies `PREDICTED.json` to `/output/`.
- `bot.mjs` — the live runner (Node 22+, stdlib only). Reads `CT_API_KEY` and
  `RACE_COMMIT8` from the environment; never commit keys.
- `race.json` — this race's parameters (legs, clips, split times, risk limits).
- `PREDICTED.json` — bind-by-receipt file for the fresh predicted.gg agent.
- `tests/` — offline checks (MPPM math, config sanity, dry-run order tagging).

Run it: `CT_API_KEY=... RACE_COMMIT8=<submitted commit, first 8 hex> node bot.mjs --config race.json`

Paper trading only: predicted.gg is a simulation, no real money moves.
