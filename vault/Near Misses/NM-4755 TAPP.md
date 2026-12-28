---
near_miss: "NM-4755"
symbol: "TAPP"
contract: "0xe1c011006BA3cf4573b4535119d4e3D712D6c1eF"
detected_at: "2026-12-25T15:11:10-05:00"
failed_check: "F4"
failed_detail: "buys/sells 73/61=1.20 (need >=2)"
margin_diff: -0.803
margin_diff_pct: -40.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 16.935
max_drawdown_pct: 0.0
chg_30m_pct: 16.935
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 14.619
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4755 TAPP

Coin: [[TAPP-e1c0c1ef]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 73/61=1.20 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +183% (need +50..+300), 1h +183% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.02 (need >=0.82)
- [[Rule F3]] PASS: liq $39,882 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 73/61=1.20 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.41 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 16.935%, max drawdown 0.0%, 30m change 16.935%, first touch neither, hypothetical exit TIME_30M 14.619% → WIN
