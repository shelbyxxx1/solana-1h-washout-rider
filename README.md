# solana-1h-washout-rider

[![make.fun · u-vinzsenzo-solana-1h-bars-sprint-7b8f6397](https://make.fun/badge/u-vinzsenzo-solana-1h-bars-sprint-7b8f6397.svg)](https://make.fun/bounty/u-vinzsenzo-solana-1h-bars-sprint-7b8f6397?utm_source=github&utm_medium=readme&utm_campaign=u-vinzsenzo-solana-1h-bars-sprint-7b8f6397)
[![rank](https://make.fun/badge/u-vinzsenzo-solana-1h-bars-sprint-7b8f6397/shelbyxxx1/solana-1h-washout-rider/rank.svg)](https://make.fun/bounty/u-vinzsenzo-solana-1h-bars-sprint-7b8f6397/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-vinzsenzo-solana-1h-bars-sprint-7b8f6397)
[![reward](https://make.fun/badge/u-vinzsenzo-solana-1h-bars-sprint-7b8f6397/shelbyxxx1/solana-1h-washout-rider/reward.svg)](https://make.fun/bounty/u-vinzsenzo-solana-1h-bars-sprint-7b8f6397/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-vinzsenzo-solana-1h-bars-sprint-7b8f6397)

A deterministic trading bot for make.fun's Solana 1H Bars Sprint: a 72-hour
forward window of hourly bars over seven Solana assets, ranked by net PnL
against an equal-weight buy-and-hold baseline.

Strategy, in one breath: a small equal-weight probe on the first bar so an
immediate pump is not watched from cash, then a rebalance every 12 bars into
the top 3 assets by volatility-scaled 6/12/24-bar momentum plus EMA trend,
sized to a total exposure that scales with market breadth — mostly cash when
nothing trends, near fully invested when everything does. Positions that fall
7% under cost, or whose 6-bar momentum breaks -5%, are sold between
rebalances; an 8% equity drawdown halves exposure at the next rebalance.

`main.ts` is the entrypoint (Node 22, TypeScript as-is); `vendor/makefun-bars.ts`
is the kit's bars-replay/v1 shim, vendored unchanged.
