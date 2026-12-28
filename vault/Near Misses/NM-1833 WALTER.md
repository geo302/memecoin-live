---
near_miss: "NM-1833"
symbol: "WALTER"
contract: "0xcdd1F973c2f10dc9637934F0e9f93bEA901E8Cf0"
detected_at: "2026-12-18T13:16:59-05:00"
failed_check: "F4"
failed_detail: "buys/sells 75/63=1.19 (need >=2)"
margin_diff: -0.81
margin_diff_pct: -40.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 35.872
max_drawdown_pct: 0.0
chg_30m_pct: 35.872
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 33.181
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1833 WALTER

Coin: [[WALTER-cdd18cf0]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 75/63=1.19 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +182% (need +50..+300), 1h +182% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $37,892 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 75/63=1.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.3 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 35.872%, max drawdown 0.0%, 30m change 35.872%, first touch TP, hypothetical exit TP 33.181% → WIN
