---
near_miss: "NM-1539"
symbol: "E/OPT"
contract: "0xb94bE96145ab28a227fA20947859Ed79A2aeeb82"
detected_at: "2026-12-17T17:39:53-05:00"
failed_check: "F4"
failed_detail: "buys/sells 68/54=1.26 (need >=2)"
margin_diff: -0.741
margin_diff_pct: -37.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 19.695
max_drawdown_pct: 0.0
chg_30m_pct: 19.695
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 17.325
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1539 EOPT

Coin: [[EOPT-b94beb82]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 68/54=1.26 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +148% (need +50..+300), 1h +148% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $34,963 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 68/54=1.26 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.36 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 19.695%, max drawdown 0.0%, 30m change 19.695%, first touch neither, hypothetical exit TIME_30M 17.325% → WIN
