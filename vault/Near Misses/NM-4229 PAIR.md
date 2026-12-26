---
near_miss: "NM-4229"
symbol: "PAIR"
contract: "0xe55B4Ba3Be0b85ba0B60427f6B722687e214AadD"
detected_at: "2026-12-24T07:07:17-05:00"
failed_check: "F4"
failed_detail: "buys/sells 66/51=1.29 (need >=2)"
margin_diff: -0.706
margin_diff_pct: -35.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 16.057
max_drawdown_pct: 0.0
chg_30m_pct: 16.057
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 13.758
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4229 PAIR

Coin: [[PAIR-e55baadd]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 66/51=1.29 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +165% (need +50..+300), 1h +165% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $38,295 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 66/51=1.29 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.46 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 16.057%, max drawdown 0.0%, 30m change 16.057%, first touch neither, hypothetical exit TIME_30M 13.758% → WIN
