---
near_miss: "NM-5003"
symbol: "FlyTrader"
contract: "0x1384F3Dd8b80594c35305F78A2bE6345F4dBb349"
detected_at: "2026-12-26T04:36:49-05:00"
failed_check: "F4"
failed_detail: "buys/sells 75/52=1.44 (need >=2)"
margin_diff: -0.558
margin_diff_pct: -27.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 16.466
max_drawdown_pct: -1.532
chg_30m_pct: 16.466
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 14.16
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-5003 FlyTrader

Coin: [[FlyTrader-1384b349]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 75/52=1.44 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +210% (need +50..+300), 1h +210% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $41,533 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 75/52=1.44 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.73 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 16.466%, max drawdown -1.532%, 30m change 16.466%, first touch neither, hypothetical exit TIME_30M 14.16% → WIN
