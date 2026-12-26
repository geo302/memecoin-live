---
near_miss: "NM-3664"
symbol: "ACR"
contract: "0xF3A82487EF25d704A805B28c3D7396D1014c0a66"
detected_at: "2026-12-22T20:54:27-05:00"
failed_check: "F4"
failed_detail: "buys/sells 149/111=1.34 (need >=2)"
margin_diff: -0.658
margin_diff_pct: -32.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1.472
max_drawdown_pct: -38.624
chg_30m_pct: -23.031
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -39.059
hypothetical_outcome: "LOSS"
smart_wallet_count: 75
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3664 ACR

Coin: [[ACR-f3a80a66]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 149/111=1.34 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +79.61% (need +50..+300), 1h +123% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.40 (need >=0.82)
- [[Rule F3]] PASS: liq $79,855 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 149/111=1.34 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.09 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, hp n/r]

## 30-minute tracking
status done, max gain 1.472%, max drawdown -38.624%, 30m change -23.031%, first touch SL, hypothetical exit STOP -39.059% → LOSS
