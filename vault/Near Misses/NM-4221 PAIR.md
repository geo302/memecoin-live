---
near_miss: "NM-4221"
symbol: "PAIR"
contract: "0xb2D4049e4713080D1Bf82680136A6356AB2E1305"
detected_at: "2026-12-24T06:39:43-05:00"
failed_check: "F4"
failed_detail: "buys/sells 58/49=1.18 (need >=2)"
margin_diff: -0.816
margin_diff_pct: -40.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 32.24
max_drawdown_pct: 0.0
chg_30m_pct: 32.24
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.908
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4221 PAIR

Coin: [[PAIR-b2d41305]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 58/49=1.18 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +143% (need +50..+300), 1h +143% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $36,707 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 58/49=1.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.27 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 32.24%, max drawdown 0.0%, 30m change 32.24%, first touch TP, hypothetical exit TP 19.908% → WIN
