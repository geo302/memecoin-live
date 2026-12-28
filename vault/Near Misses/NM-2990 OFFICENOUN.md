---
near_miss: "NM-2990"
symbol: "OFFICENOUN"
contract: "0x43B906bCA704B3617d13128f9ee49920129aE73b"
detected_at: "2026-12-21T00:53:58-05:00"
failed_check: "F4"
failed_detail: "buys/sells 88/74=1.19 (need >=2)"
margin_diff: -0.811
margin_diff_pct: -40.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 16.658
max_drawdown_pct: 0.0
chg_30m_pct: 11.334
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 9.129
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2990 OFFICENOUN

Coin: [[OFFICENOUN-43b9e73b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 88/74=1.19 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +234% (need +50..+300), 1h +234% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.00 (need >=0.82)
- [[Rule F3]] PASS: liq $41,546 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 88/74=1.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.38 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 16.658%, max drawdown 0.0%, 30m change 11.334%, first touch neither, hypothetical exit TIME_30M 9.129% → WIN
