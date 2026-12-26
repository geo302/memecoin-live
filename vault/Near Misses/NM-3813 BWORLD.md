---
near_miss: "NM-3813"
symbol: "BWORLD"
contract: "0xbd8755AC96cFa666596a93B05Be1D6aE29ed8791"
detected_at: "2026-12-23T06:02:21-05:00"
failed_check: "F4"
failed_detail: "buys/sells 63/55=1.15 (need >=2)"
margin_diff: -0.855
margin_diff_pct: -42.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 34.66
max_drawdown_pct: 0.0
chg_30m_pct: 33.837
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 31.994
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3813 BWORLD

Coin: [[BWORLD-bd878791]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 63/55=1.15 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +156% (need +50..+300), 1h +156% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $36,477 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 63/55=1.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.16 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 34.66%, max drawdown 0.0%, 30m change 33.837%, first touch TP, hypothetical exit TP 31.994% → WIN
