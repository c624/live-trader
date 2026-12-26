# Slow Maker: paper market making on weather brackets

Started 2026-10-25T23:23:53+00:00; tick 17228, 75 markets quoted now. Quotes 1c inside the best bid and ask, 10 a side, inventory capped at 50 per market, refreshed about every 5 minutes; maker fee charged on every fill.

**Verdict:** **Failed**: the 95% interval does not lie above zero.

| Fills | Contracts | Spread earned | Fees | Settled city-days | P&L per contract (settled) | 95% interval | Open inventory |
|---|---|---|---|---|---|---|---|
| 243124 | 975567 | $+17,916.97 | $4,405.12 | 1532 | -2.15c | -2.30c to -2.00c | 3819 |

Markouts (mid after the fill against our price, per contract; negative means picked off): 5 min -0.98c over 975142, 60 min -1.40c over 971950.

Settled P&L so far: $-20,487.27.

