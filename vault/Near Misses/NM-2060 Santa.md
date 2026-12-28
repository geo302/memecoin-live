---
near_miss: "NM-2060"
symbol: "Santa"
contract: "0x61C85667B1d8BbE9929C002bfC9C40b61662c215"
detected_at: "2026-12-19T00:43:36-05:00"
failed_check: "F4"
failed_detail: "buys/sells 124/74=1.68 (need >=2)"
margin_diff: -0.324
margin_diff_pct: -16.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 4.049
max_drawdown_pct: 0.0
chg_30m_pct: 2.641
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 0.608
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2060 Santa

Coin: [[Santa-61c8c215]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 124/74=1.68 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +170% (need +50..+300), 1h +592% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.73 (need >=0.82)
- [[Rule F3]] PASS: liq $26,710 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 124/74=1.68 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.09 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 4.049%, max drawdown 0.0%, 30m change 2.641%, first touch neither, hypothetical exit F6_TIME 0.608% → WIN
