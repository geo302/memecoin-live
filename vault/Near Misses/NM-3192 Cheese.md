---
near_miss: "NM-3192"
symbol: "Cheese"
contract: "0x358264952bFa0278Acb129a21c21ebd329BCd819"
detected_at: "2026-12-21T15:13:15-05:00"
failed_check: "F4"
failed_detail: "buys/sells 76/64=1.19 (need >=2)"
margin_diff: -0.812
margin_diff_pct: -40.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 24.004
max_drawdown_pct: 0.0
chg_30m_pct: 16.261
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.549
hypothetical_outcome: "WIN"
smart_wallet_count: 21
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3192 Cheese

Coin: [[Cheese-3582d819]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 76/64=1.19 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +226% (need +50..+300), 1h +226% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $40,107 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 76/64=1.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.26 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 24.004%, max drawdown 0.0%, 30m change 16.261%, first touch TP, hypothetical exit TP 21.549% → WIN
