---
near_miss: "NM-2249"
symbol: "CLANK"
contract: "0xFE20407A7718B1758dBc0720b36A11f61CCE89EB"
detected_at: "2026-12-19T09:22:20-05:00"
failed_check: "F4"
failed_detail: "buys/sells 218/135=1.61 (need >=2)"
margin_diff: -0.385
margin_diff_pct: -19.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 2.023
max_drawdown_pct: -34.996
chg_30m_pct: -26.56
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -26.39
hypothetical_outcome: "LOSS"
smart_wallet_count: 78
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2249 CLANK

Coin: [[CLANK-fe2089eb]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 218/135=1.61 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +59.26% (need +50..+300), 1h +1547% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.45 (need >=0.82)
- [[Rule F3]] PASS: liq $55,581 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 218/135=1.61 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.68 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, hp n/r]

## 30-minute tracking
status done, max gain 2.023%, max drawdown -34.996%, 30m change -26.56%, first touch SL, hypothetical exit STOP -26.39% → LOSS
