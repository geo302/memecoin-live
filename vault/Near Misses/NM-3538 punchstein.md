---
near_miss: "NM-3538"
symbol: "punchstein"
contract: "0xdA064F56eef8c61CFd42A5C538af3263340B25Bd"
detected_at: "2026-12-22T12:50:29-05:00"
failed_check: "F4"
failed_detail: "buys/sells 94/77=1.22 (need >=2)"
margin_diff: -0.779
margin_diff_pct: -38.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 34.069
max_drawdown_pct: 0.0
chg_30m_pct: 34.069
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.706
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3538 punchstein

Coin: [[punchstein-da0625bd]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 94/77=1.22 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +205% (need +50..+300), 1h +205% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.09 (need >=0.82)
- [[Rule F3]] PASS: liq $38,432 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 94/77=1.22 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.54 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 34.069%, max drawdown 0.0%, 30m change 34.069%, first touch TP, hypothetical exit TP 21.706% → WIN
