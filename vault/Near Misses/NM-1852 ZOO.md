---
near_miss: "NM-1852"
symbol: "ZOO"
contract: "0x0aC241f7c1698E2Ab10181e9ee2C56Bde6C7aD9B"
detected_at: "2026-12-18T14:20:28-05:00"
failed_check: "F4"
failed_detail: "buys/sells 95/77=1.23 (need >=2)"
margin_diff: -0.766
margin_diff_pct: -38.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 14.813
max_drawdown_pct: 0.0
chg_30m_pct: 14.136
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 11.876
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1852 ZOO

Coin: [[ZOO-0ac2ad9b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 95/77=1.23 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +189% (need +50..+300), 1h +189% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.13 (need >=0.82)
- [[Rule F3]] PASS: liq $38,262 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 95/77=1.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.6 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 14.813%, max drawdown 0.0%, 30m change 14.136%, first touch neither, hypothetical exit TIME_30M 11.876% → WIN
