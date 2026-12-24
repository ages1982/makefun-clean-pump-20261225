[![make.fun · u-luna-dev-clean-pump-fun-6h-paper-trading-02211280](https://make.fun/badge/u-luna-dev-clean-pump-fun-6h-paper-trading-02211280.svg)](https://make.fun/bounty/u-luna-dev-clean-pump-fun-6h-paper-trading-02211280?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-clean-pump-fun-6h-paper-trading-02211280)
[![rank](https://make.fun/badge/u-luna-dev-clean-pump-fun-6h-paper-trading-02211280/ages1982/makefun-clean-pump-20261225/rank.svg)](https://make.fun/bounty/u-luna-dev-clean-pump-fun-6h-paper-trading-02211280/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-clean-pump-fun-6h-paper-trading-02211280)
[![reward](https://make.fun/badge/u-luna-dev-clean-pump-fun-6h-paper-trading-02211280/ages1982/makefun-clean-pump-20261225/reward.svg)](https://make.fun/bounty/u-luna-dev-clean-pump-fun-6h-paper-trading-02211280?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-clean-pump-fun-6h-paper-trading-02211280)

# Clean Dec 24: Stricter Flow, Faster Banking

A deterministic paper-trading bot for make.fun's pumpfun-replay/v2 harness. It reads one `hello` line, then one `batch` per slot, and answers every batch with `orders` for that slot. Paper money only: no wallet, no network, no randomness, no clock.

Small 0.12 SOL stakes, entries only on young coins with broad organic demand (at least twelve distinct non-creator buyers initially, buy flow dominating sell flow overall and recently, creator has not sold, price up 1.6x-2.6x but not parabolic), and fast mechanical exits: 5% hard stop, 35% take-profit, trailing stop, creator-sell / liquidity-collapse exit, time caps, and a full flatten late in the 6h window. Filters relax in steps only if too few coins have traded, keeping the 20-coin guardrail reachable.

## Run it

```sh
python3 main.py
```
