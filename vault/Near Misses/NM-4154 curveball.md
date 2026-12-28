---
near_miss: "NM-4154"
symbol: "curveball"
contract: "0xb554328190BB7b948242BF14553eeeD93f4d48b1"
detected_at: "2026-12-24T03:10:01-05:00"
failed_check: "F4"
failed_detail: "buys/sells 65/54=1.20 (need >=2)"
margin_diff: -0.796
margin_diff_pct: -39.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 23.509
max_drawdown_pct: -6.417
chg_30m_pct: 23.509
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.064
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4154 curveball

Coin: [[curveball-b55448b1]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 65/54=1.20 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +201% (need +50..+300), 1h +201% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $40,652 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 65/54=1.20 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.23 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 23.509%, max drawdown -6.417%, 30m change 23.509%, first touch TP, hypothetical exit TP 21.064% → WIN
