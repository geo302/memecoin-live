---
near_miss: "NM-2087"
symbol: "CLAV"
contract: "0xdEA11fE8674DE35004421aaFC1099444d4EFdAdC"
detected_at: "2026-12-19T01:50:14-05:00"
failed_check: "F4"
failed_detail: "buys/sells 70/60=1.17 (need >=2)"
margin_diff: -0.833
margin_diff_pct: -41.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 22.554
max_drawdown_pct: 0.0
chg_30m_pct: 22.554
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.127
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2087 CLAV

Coin: [[CLAV-dea1dadc]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 70/60=1.17 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +190% (need +50..+300), 1h +190% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $40,083 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 70/60=1.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.18 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 22.554%, max drawdown 0.0%, 30m change 22.554%, first touch TP, hypothetical exit TP 20.127% → WIN
