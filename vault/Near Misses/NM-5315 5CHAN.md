---
near_miss: "NM-5315"
symbol: "5CHAN"
contract: "0x89C5EEA61a4cf7DE347a2c33c25CA6e959b038bB"
detected_at: "2026-12-26T22:06:26-05:00"
failed_check: "F1"
failed_detail: "5m +326% (need +50..+300), 1h +326% (need <= +3500)"
margin_diff: 26.0
margin_diff_pct: 8.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 15.552
max_drawdown_pct: 0.0
chg_30m_pct: 15.552
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 13.264
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-5315 5CHAN

Coin: [[5CHAN-89c538bb]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +326% (need +50..+300), 1h +326% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +326% (need +50..+300), 1h +326% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.11 (need >=0.82)
- [[Rule F3]] PASS: liq $21,151 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 73/31=2.35 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.82 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 15.552%, max drawdown 0.0%, 30m change 15.552%, first touch neither, hypothetical exit TIME_30M 13.264% → WIN
