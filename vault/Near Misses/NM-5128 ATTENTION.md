---
near_miss: "NM-5128"
symbol: "ATTENTION"
contract: "0x0630e47e6bca4ec814506a8f76e30b7e1367a6b7"
detected_at: "2026-12-26T12:09:24-05:00"
failed_check: "F4"
failed_detail: "buys/sells 92/49=1.88 (need >=2)"
margin_diff: -0.122
margin_diff_pct: -6.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 37.905
max_drawdown_pct: 0.0
chg_30m_pct: 37.905
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 35.174
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-5128 ATTENTION

Coin: [[ATTENTION-0630a6b7]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 92/49=1.88 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +210.26% (need +50..+300), 1h +210.26% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.03 (need >=0.82)
- [[Rule F3]] PASS: liq $38,572 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 92/49=1.88 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.79 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 37.905%, max drawdown 0.0%, 30m change 37.905%, first touch TP, hypothetical exit TP 35.174% → WIN
