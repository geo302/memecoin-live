---
near_miss: "NM-3310"
symbol: "Pilly"
contract: "0x93a897714BEC601288AEcB513a41961093d9D34E"
detected_at: "2026-12-21T23:03:26-05:00"
failed_check: "F4"
failed_detail: "buys/sells 67/57=1.18 (need >=2)"
margin_diff: -0.825
margin_diff_pct: -41.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 14.321
max_drawdown_pct: 0.0
chg_30m_pct: 13.949
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 11.693
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3310 Pilly

Coin: [[Pilly-93a8d34e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 67/57=1.18 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +185% (need +50..+300), 1h +185% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $38,251 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 67/57=1.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.18 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 14.321%, max drawdown 0.0%, 30m change 13.949%, first touch neither, hypothetical exit TIME_30M 11.693% → WIN
