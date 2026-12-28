---
near_miss: "NM-3694"
symbol: "SOLG"
contract: "0x5Da850800F7FAc999E38bb2511e3E75A698d2b98"
detected_at: "2026-12-22T22:20:10-05:00"
failed_check: "F4"
failed_detail: "buys/sells 79/65=1.22 (need >=2)"
margin_diff: -0.785
margin_diff_pct: -39.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 24.654
max_drawdown_pct: 0.0
chg_30m_pct: 9.425
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.185
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3694 SOLG

Coin: [[SOLG-5da82b98]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 79/65=1.22 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +206% (need +50..+300), 1h +206% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.97 (need >=0.82)
- [[Rule F3]] PASS: liq $41,460 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 79/65=1.22 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.4 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 24.654%, max drawdown 0.0%, 30m change 9.425%, first touch TP, hypothetical exit TP 22.185% → WIN
