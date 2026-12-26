---
near_miss: "NM-2534"
symbol: "INSTAR"
contract: "0x82b0359f66764A2Be27A7E1b30A48112814895Cd"
detected_at: "2026-12-20T00:16:26-05:00"
failed_check: "F4"
failed_detail: "buys/sells 77/59=1.31 (need >=2)"
margin_diff: -0.695
margin_diff_pct: -34.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 11.543
max_drawdown_pct: 0.0
chg_30m_pct: 4.698
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 2.625
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2534 INSTAR

Coin: [[INSTAR-82b095cd]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 77/59=1.31 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +197% (need +50..+300), 1h +197% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $40,047 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 77/59=1.31 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.5 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 11.543%, max drawdown 0.0%, 30m change 4.698%, first touch neither, hypothetical exit TIME_30M 2.625% → WIN
