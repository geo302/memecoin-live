---
near_miss: "NM-4133"
symbol: "LEAR"
contract: "0xbA6D1c01d4F4e9Bd666871380d9F5132908f6641"
detected_at: "2026-12-24T02:00:01-05:00"
failed_check: "F4"
failed_detail: "buys/sells 75/62=1.21 (need >=2)"
margin_diff: -0.79
margin_diff_pct: -39.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 16.557
max_drawdown_pct: 0.0
chg_30m_pct: 16.557
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 14.249
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4133 LEAR

Coin: [[LEAR-ba6d6641]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 75/62=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +266% (need +50..+300), 1h +266% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $44,324 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 75/62=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.25 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 16.557%, max drawdown 0.0%, 30m change 16.557%, first touch neither, hypothetical exit TIME_30M 14.249% → WIN
