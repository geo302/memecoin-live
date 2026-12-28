---
near_miss: "NM-1716"
symbol: "RoboClaw"
contract: "0xCd0506f16cBA8e8dfD5a8861eeA5AbE43DD1D5EE"
detected_at: "2026-12-18T06:34:09-05:00"
failed_check: "F4"
failed_detail: "buys/sells 84/68=1.24 (need >=2)"
margin_diff: -0.765
margin_diff_pct: -38.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 11.65
max_drawdown_pct: 0.0
chg_30m_pct: 11.65
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 9.439
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1716 RoboClaw

Coin: [[RoboClaw-cd05d5ee]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 84/68=1.24 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +232% (need +50..+300), 1h +232% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.90 (need >=0.82)
- [[Rule F3]] PASS: liq $39,431 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 84/68=1.24 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.37 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 11.65%, max drawdown 0.0%, 30m change 11.65%, first touch neither, hypothetical exit TIME_30M 9.439% → WIN
