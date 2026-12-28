---
near_miss: "NM-5030"
symbol: "Freenet"
contract: "0xa507B6A8aAD0F9302d5fAdd37F8336847699b86E"
detected_at: "2026-12-26T06:06:41-05:00"
failed_check: "F4"
failed_detail: "buys/sells 80/60=1.33 (need >=2)"
margin_diff: -0.667
margin_diff_pct: -33.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 37.798
max_drawdown_pct: 0.0
chg_30m_pct: 37.798
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 35.069
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-5030 Freenet

Coin: [[Freenet-a507b86e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 80/60=1.33 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +198% (need +50..+300), 1h +198% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.03 (need >=0.82)
- [[Rule F3]] PASS: liq $40,922 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 80/60=1.33 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.7 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 37.798%, max drawdown 0.0%, 30m change 37.798%, first touch TP, hypothetical exit TP 35.069% → WIN
