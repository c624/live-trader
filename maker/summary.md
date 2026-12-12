# Slow Maker: paper market making on weather brackets

Started 2026-10-25T23:23:53+00:00; tick 13301, 28 markets quoted now. Quotes 1c inside the best bid and ask, 10 a side, inventory capped at 50 per market, refreshed about every 5 minutes; maker fee charged on every fill.

**Verdict:** **Failed**: the 95% interval does not lie above zero.

| Fills | Contracts | Spread earned | Fees | Settled city-days | P&L per contract (settled) | 95% interval | Open inventory |
|---|---|---|---|---|---|---|---|
| 181471 | 729770 | $+12,330.21 | $3,293.71 | 1082 | -2.08c | -2.26c to -1.91c | 3649 |

Markouts (mid after the fill against our price, per contract; negative means picked off): 5 min -0.98c over 729684, 60 min -1.35c over 728961.

Settled P&L so far: $-14,771.22.

