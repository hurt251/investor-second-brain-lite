---
tags: [stocks, learn, orders]
created: 2026-12-02
hub: "[[Stocks]]"
---
# Order Types

How to tell the broker what to do. Basic definitions are in [[Glossary]]; this note shows when to use each.

| Order | What it does | Use when | Risk |
|---|---|---|---|
| **Market** | Buy/sell now at the best available price | Big, busy stocks/ETFs in regular hours | Price can be worse than expected (slippage) |
| **Limit** | Only at your price or better | Want price control; thin or jumpy stocks | Might never fill |
| **Stop (stop-loss)** | Becomes a market order when price hits your stop | Capping a loss | Can fill far below the stop in a gap |
| **Stop-limit** | Becomes a limit order at the stop | Want control after the stop triggers | Might not sell at all in a crash |
| **Trailing stop** | Stop that follows the price up by a set amount or % | Locking in gains while letting winners run | Normal wiggles can trigger it |
| **Take-profit** | Sells at a target price | Locking in a planned gain | Caps upside |

## How long an order lasts
- **Day:** cancels at the close if not filled.
- **GTC (good 'til cancelled):** stays open, often up to ~60–90 days depending on broker.

## Examples
- Buy VOO with a **limit** at $650: fills only at $650 or lower.
- Own AAPL at $350, **stop-loss** at $320: if it drops to $320, it sells (maybe a bit lower).

## Related
[[Stocks]] · [[Glossary]] · [[Stop-Losses Explained]] · [[Market Hours]]
