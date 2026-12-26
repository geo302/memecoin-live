---
near_miss: "NM-3308"
symbol: "Pilly"
contract: "0x718Ac8353cAB78d8737421034c18e5C64dBDc65b"
detected_at: "2026-12-21T22:56:59-05:00"
failed_check: "F4"
failed_detail: "buys/sells 70/63=1.11 (need >=2)"
margin_diff: -0.889
margin_diff_pct: -44.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 15.39
max_drawdown_pct: 0.0
chg_30m_pct: 7.854
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 5.719
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3308 Pilly

Coin: [[Pilly-718ac65b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 70/63=1.11 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +176% (need +50..+300), 1h +176% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $37,682 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 70/63=1.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.09 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 15.39%, max drawdown 0.0%, 30m change 7.854%, first touch neither, hypothetical exit TIME_30M 5.719% → WIN
