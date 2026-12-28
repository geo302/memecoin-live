---
near_miss: "NM-3872"
symbol: "PUMPC"
contract: "0xcA6935B33d4652768E78204aa28891CdaF393046"
detected_at: "2026-12-23T09:54:12-05:00"
failed_check: "F4"
failed_detail: "buys/sells 80/74=1.08 (need >=2)"
margin_diff: -0.919
margin_diff_pct: -45.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 3.353
max_drawdown_pct: 0.0
chg_30m_pct: 3.353
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 1.306
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3872 PUMPC

Coin: [[PUMPC-ca693046]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 80/74=1.08 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +235% (need +50..+300), 1h +235% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.01 (need >=0.82)
- [[Rule F3]] PASS: liq $41,090 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 80/74=1.08 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.17 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 3.353%, max drawdown 0.0%, 30m change 3.353%, first touch neither, hypothetical exit F6_TIME 1.306% → WIN
