# Slow Maker: paper market making on weather brackets

Started 2026-10-25T23:23:53+00:00; tick 19051, 128 markets quoted now. Quotes 1c inside the best bid and ask, 10 a side, inventory capped at 50 per market, refreshed about every 5 minutes; maker fee charged on every fill.

**Verdict:** **Failed**: the 95% interval does not lie above zero.

| Fills | Contracts | Spread earned | Fees | Settled city-days | P&L per contract (settled) | 95% interval | Open inventory |
|---|---|---|---|---|---|---|---|
| 271349 | 1091007 | $+20,390.84 | $4,941.57 | 1778 | -2.19c | -2.33c to -2.05c | 4058 |

Markouts (mid after the fill against our price, per contract; negative means picked off): 5 min -0.95c over 1090476, 60 min -1.39c over 1086148.

Settled P&L so far: $-23,473.63.

