---
near_miss: "NM-0638"
symbol: "SVAG"
contract: "0x7c279609B5DbD1e3A82b1D6C6dCff880063fad2c"
detected_at: "2026-12-13T13:21:41-05:00"
failed_check: "F1"
failed_detail: "5m +763% (need +50..+300), 1h +964% (need <= +3500)"
margin_diff: 463.0
margin_diff_pct: 154.33
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 624.243
max_drawdown_pct: -0.992
chg_30m_pct: 397.075
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.234
hypothetical_outcome: "WIN"
smart_wallet_count: 21
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0638 SVAG

Coin: [[SVAG-7c27ad2c]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +763% (need +50..+300), 1h +964% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +763% (need +50..+300), 1h +964% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.27 (need >=0.82)
- [[Rule F3]] PASS: liq $20,459 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 79/21=3.76 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 17.79 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [top10 9.9%, hp n/r]

## 30-minute tracking
status done, max gain 624.243%, max drawdown -0.992%, 30m change 397.075%, first touch TP, hypothetical exit TP 21.234% → WIN
