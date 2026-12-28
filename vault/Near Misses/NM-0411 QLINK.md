---
near_miss: "NM-0411"
symbol: "QLINK"
contract: "0xb200000000000000000000D0f6Ee010eC24cd0bE"
detected_at: "2026-12-11T06:54:10-05:00"
failed_check: "F4"
failed_detail: "buys/sells 341/244=1.40 (need >=2)"
margin_diff: -0.602
margin_diff_pct: -30.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 25.521
max_drawdown_pct: -28.226
chg_30m_pct: -18.698
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.918
hypothetical_outcome: "WIN"
smart_wallet_count: 60
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0411 QLINK

Coin: [[QLINK-b200d0be]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 341/244=1.40 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +50.05% (need +50..+300), 1h +473% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.06 (need >=0.82)
- [[Rule F3]] PASS: liq $27,613 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 341/244=1.40 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.85 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 25.521%, max drawdown -28.226%, 30m change -18.698%, first touch TP, hypothetical exit TP 22.918% → WIN
