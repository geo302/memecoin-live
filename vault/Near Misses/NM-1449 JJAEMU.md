---
near_miss: "NM-1449"
symbol: "JJAEMU"
contract: "0x0961fEBC2f349483F080196C1Bc61E3162730A2b"
detected_at: "2026-12-17T12:34:49-05:00"
failed_check: "F4"
failed_detail: "buys/sells 59/54=1.09 (need >=2)"
margin_diff: -0.907
margin_diff_pct: -45.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 50.36
max_drawdown_pct: 0.0
chg_30m_pct: 49.239
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 29.333
hypothetical_outcome: "WIN"
smart_wallet_count: 33
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1449 JJAEMU

Coin: [[JJAEMU-09610a2b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 59/54=1.09 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +122% (need +50..+300), 1h +122% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $33,542 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 59/54=1.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.03 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 50.36%, max drawdown 0.0%, 30m change 49.239%, first touch TP, hypothetical exit TP 29.333% → WIN
