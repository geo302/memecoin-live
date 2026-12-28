---
near_miss: "NM-2042"
symbol: "Santa"
contract: "0x1c89b23074b82d3AE61433Ae443ef0357Bbb2C49"
detected_at: "2026-12-19T00:03:40-05:00"
failed_check: "F4"
failed_detail: "buys/sells 62/56=1.11 (need >=2)"
margin_diff: -0.893
margin_diff_pct: -44.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 23.621
max_drawdown_pct: -7.982
chg_30m_pct: 23.621
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.173
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2042 Santa

Coin: [[Santa-1c892c49]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 62/56=1.11 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +164% (need +50..+300), 1h +164% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $38,006 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 62/56=1.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.08 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 23.621%, max drawdown -7.982%, 30m change 23.621%, first touch TP, hypothetical exit TP 21.173% → WIN
