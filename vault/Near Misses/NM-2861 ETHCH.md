---
near_miss: "NM-2861"
symbol: "ETHCH"
contract: "0x5E9e927A142AF004B4344978Dc2a2f554b40d078"
detected_at: "2026-12-20T16:20:43-05:00"
failed_check: "F4"
failed_detail: "buys/sells 101/87=1.16 (need >=2)"
margin_diff: -0.839
margin_diff_pct: -41.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 33.293
max_drawdown_pct: 0.0
chg_30m_pct: 33.293
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 27.591
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2861 ETHCH

Coin: [[ETHCH-5e9ed078]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 101/87=1.16 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +186% (need +50..+300), 1h +186% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.24 (need >=0.82)
- [[Rule F3]] PASS: liq $39,342 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 101/87=1.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.56 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 33.293%, max drawdown 0.0%, 30m change 33.293%, first touch TP, hypothetical exit TP 27.591% → WIN
