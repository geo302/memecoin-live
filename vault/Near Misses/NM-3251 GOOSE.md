---
near_miss: "NM-3251"
symbol: "GOOSE"
contract: "0x4E757793Cd68b39533774AaeF9523fE641feB0Ca"
detected_at: "2026-12-21T19:31:59-05:00"
failed_check: "F1"
failed_detail: "5m +64.85% (need +50..+300), 1h +3834% (need <= +3500)"
margin_diff: 0
margin_diff_pct: 0.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 715.339
max_drawdown_pct: -98.231
chg_30m_pct: -98.231
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 56.022
hypothetical_outcome: "WIN"
smart_wallet_count: 25
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-3251 GOOSE

Coin: [[GOOSE-4e75b0ca]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +64.85% (need +50..+300), 1h +3834% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +64.85% (need +50..+300), 1h +3834% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 5.13 (need >=0.82)
- [[Rule F3]] PASS: liq $20,988 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 203/52=3.90 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 19.81 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 715.339%, max drawdown -98.231%, 30m change -98.231%, first touch TP, hypothetical exit TP 56.022% → WIN
