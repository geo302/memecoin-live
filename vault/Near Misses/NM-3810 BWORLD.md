---
near_miss: "NM-3810"
symbol: "BWORLD"
contract: "0x73cA76Cc9108e196a2e07E27b7dD21A0f3a515df"
detected_at: "2026-12-23T05:49:58-05:00"
failed_check: "F4"
failed_detail: "buys/sells 70/60=1.17 (need >=2)"
margin_diff: -0.833
margin_diff_pct: -41.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 25.394
max_drawdown_pct: 0.0
chg_30m_pct: 25.394
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.911
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3810 BWORLD

Coin: [[BWORLD-73ca15df]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 70/60=1.17 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +178% (need +50..+300), 1h +178% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.96 (need >=0.82)
- [[Rule F3]] PASS: liq $38,062 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 70/60=1.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.3 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 25.394%, max drawdown 0.0%, 30m change 25.394%, first touch TP, hypothetical exit TP 22.911% → WIN
