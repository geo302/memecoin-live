---
near_miss: "NM-1624"
symbol: "Capinu"
contract: "0x682BE0540156768Eb5C40311DE4CF6B00A3e8eab"
detected_at: "2026-12-17T23:34:32-05:00"
failed_check: "F4"
failed_detail: "buys/sells 70/60=1.17 (need >=2)"
margin_diff: -0.833
margin_diff_pct: -41.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 32.964
max_drawdown_pct: -3.494
chg_30m_pct: 32.964
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 30.332
hypothetical_outcome: "WIN"
smart_wallet_count: 31
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1624 Capinu

Coin: [[Capinu-682b8eab]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 70/60=1.17 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +220% (need +50..+300), 1h +220% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $38,418 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 70/60=1.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.17 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 32.964%, max drawdown -3.494%, 30m change 32.964%, first touch TP, hypothetical exit TP 30.332% → WIN
