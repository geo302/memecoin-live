---
near_miss: "NM-0564"
symbol: "COGE"
contract: "0x45519f229d1395916e805cc0060fa68044652668"
detected_at: "2026-12-13T01:40:28-05:00"
failed_check: "F1"
failed_detail: "5m +373% (need +50..+300), 1h +373% (need <= +3500)"
margin_diff: 73.0
margin_diff_pct: 24.33
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 44.392
max_drawdown_pct: 0.0
chg_30m_pct: 38.617
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 41.533
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0564 COGE

Coin: [[COGE-45512668]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +373% (need +50..+300), 1h +373% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +373% (need +50..+300), 1h +373% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $21,098 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 54/25=2.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.21 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 44.392%, max drawdown 0.0%, 30m change 38.617%, first touch TP, hypothetical exit TP 41.533% → WIN
