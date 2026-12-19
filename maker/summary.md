# Slow Maker: paper market making on weather brackets

Started 2026-10-25T23:23:53+00:00; tick 15317, 105 markets quoted now. Quotes 1c inside the best bid and ask, 10 a side, inventory capped at 50 per market, refreshed about every 5 minutes; maker fee charged on every fill.

**Verdict:** **Failed**: the 95% interval does not lie above zero.

| Fills | Contracts | Spread earned | Fees | Settled city-days | P&L per contract (settled) | 95% interval | Open inventory |
|---|---|---|---|---|---|---|---|
| 209710 | 840342 | $+14,802.36 | $3,799.07 | 1296 | -2.11c | -2.27c to -1.95c | 3244 |

Markouts (mid after the fill against our price, per contract; negative means picked off): 5 min -0.95c over 839958, 60 min -1.37c over 837233.

Settled P&L so far: $-17,524.79.

