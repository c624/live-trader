# Slow Maker: paper market making on weather brackets

Started 2026-10-25T23:23:53+00:00; tick 15318, 113 markets quoted now. Quotes 1c inside the best bid and ask, 10 a side, inventory capped at 50 per market, refreshed about every 5 minutes; maker fee charged on every fill.

**Verdict:** **Failed**: the 95% interval does not lie above zero.

| Fills | Contracts | Spread earned | Fees | Settled city-days | P&L per contract (settled) | 95% interval | Open inventory |
|---|---|---|---|---|---|---|---|
| 209729 | 840432 | $+14,803.14 | $3,799.46 | 1296 | -2.11c | -2.27c to -1.95c | 3312 |

Markouts (mid after the fill against our price, per contract; negative means picked off): 5 min -0.95c over 840045, 60 min -1.37c over 837366.

Settled P&L so far: $-17,524.79.

