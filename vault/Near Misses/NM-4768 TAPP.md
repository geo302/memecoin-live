---
near_miss: "NM-4768"
symbol: "TAPP"
contract: "0xb00fd7c7b983b357Eb5590D218A7117dACffF5b8"
detected_at: "2026-12-25T15:59:59-05:00"
failed_check: "F4"
failed_detail: "buys/sells 65/60=1.08 (need >=2)"
margin_diff: -0.917
margin_diff_pct: -45.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 6.691
max_drawdown_pct: 0.0
chg_30m_pct: 4.122
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 2.06
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4768 TAPP

Coin: [[TAPP-b00ff5b8]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 65/60=1.08 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +183% (need +50..+300), 1h +183% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $39,796 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 65/60=1.08 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.09 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 6.691%, max drawdown 0.0%, 30m change 4.122%, first touch neither, hypothetical exit F6_TIME 2.06% → WIN
