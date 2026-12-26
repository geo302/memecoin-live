---
near_miss: "NM-3881"
symbol: "DOOMSCROLL"
contract: "0x092c1F0578faAddb5aa4a343A8F73Df96f8842bC"
detected_at: "2026-12-23T10:20:12-05:00"
failed_check: "F4"
failed_detail: "buys/sells 73/66=1.11 (need >=2)"
margin_diff: -0.894
margin_diff_pct: -44.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 20.905
max_drawdown_pct: 0.0
chg_30m_pct: 20.905
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 18.511
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3881 DOOMSCROLL

Coin: [[DOOMSCROLL-092c42bc]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 73/66=1.11 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +199% (need +50..+300), 1h +199% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.00 (need >=0.82)
- [[Rule F3]] PASS: liq $38,824 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 73/66=1.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.21 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 20.905%, max drawdown 0.0%, 30m change 20.905%, first touch neither, hypothetical exit TIME_30M 18.511% → WIN
