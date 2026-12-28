---
near_miss: "NM-4090"
symbol: "LEAR"
contract: "0xf0C9e5D8cf109D28cF48c5af75e21D4853B18266"
detected_at: "2026-12-23T23:37:45-05:00"
failed_check: "F4"
failed_detail: "buys/sells 58/52=1.12 (need >=2)"
margin_diff: -0.885
margin_diff_pct: -44.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.863
max_drawdown_pct: 0.0
chg_30m_pct: 0.863
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.135
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4090 LEAR

Coin: [[LEAR-f0c98266]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 58/52=1.12 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +142% (need +50..+300), 1h +142% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.82 (need >=0.82)
- [[Rule F3]] PASS: liq $35,791 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 58/52=1.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.05 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 0.863%, max drawdown 0.0%, 30m change 0.863%, first touch neither, hypothetical exit F6_TIME -1.135% → LOSS
