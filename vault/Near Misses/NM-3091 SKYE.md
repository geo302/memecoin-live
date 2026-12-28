---
near_miss: "NM-3091"
symbol: "SKYE"
contract: "0x5d4b830AC871344ae2F21154209358298B37Bb0C"
detected_at: "2026-12-21T09:01:31-05:00"
failed_check: "F4"
failed_detail: "buys/sells 65/58=1.12 (need >=2)"
margin_diff: -0.879
margin_diff_pct: -43.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 19.096
max_drawdown_pct: 0.0
chg_30m_pct: 15.52
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 13.232
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3091 SKYE

Coin: [[SKYE-5d4bbb0c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 65/58=1.12 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +165% (need +50..+300), 1h +165% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $36,476 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 65/58=1.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.1 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 19.096%, max drawdown 0.0%, 30m change 15.52%, first touch neither, hypothetical exit TIME_30M 13.232% → WIN
