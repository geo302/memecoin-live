---
near_miss: "NM-3184"
symbol: "Damien"
contract: "0xadF72467f634899726bb8522d58B714879774932"
detected_at: "2026-12-21T14:36:56-05:00"
failed_check: "F4"
failed_detail: "buys/sells 74/62=1.19 (need >=2)"
margin_diff: -0.806
margin_diff_pct: -40.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 11.481
max_drawdown_pct: 0.0
chg_30m_pct: 11.481
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 9.273
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3184 Damien

Coin: [[Damien-adf74932]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 74/62=1.19 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +165% (need +50..+300), 1h +165% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.06 (need >=0.82)
- [[Rule F3]] PASS: liq $36,165 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 74/62=1.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.45 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 11.481%, max drawdown 0.0%, 30m change 11.481%, first touch neither, hypothetical exit TIME_30M 9.273% → WIN
