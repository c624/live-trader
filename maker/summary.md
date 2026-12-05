# Slow Maker: paper market making on weather brackets

Started 2026-10-25T23:23:53+00:00; tick 11564, 39 markets quoted now. Quotes 1c inside the best bid and ask, 10 a side, inventory capped at 50 per market, refreshed about every 5 minutes; maker fee charged on every fill.

**Verdict:** **Failed**: the 95% interval does not lie above zero.

| Fills | Contracts | Spread earned | Fees | Settled city-days | P&L per contract (settled) | 95% interval | Open inventory |
|---|---|---|---|---|---|---|---|
| 159453 | 639801 | $+10,723.76 | $2,881.03 | 938 | -2.05c | -2.24c to -1.86c | 3477 |

Markouts (mid after the fill against our price, per contract; negative means picked off): 5 min -0.99c over 639628, 60 min -1.32c over 638939.

Settled P&L so far: $-12,730.72.

