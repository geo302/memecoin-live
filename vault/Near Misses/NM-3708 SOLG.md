---
near_miss: "NM-3708"
symbol: "SOLG"
contract: "0x562e2637f98fB662146b7055005C3d2ca8C645C4"
detected_at: "2026-12-22T23:20:26-05:00"
failed_check: "F4"
failed_detail: "buys/sells 92/70=1.31 (need >=2)"
margin_diff: -0.686
margin_diff_pct: -34.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 10.784
max_drawdown_pct: 0.0
chg_30m_pct: 2.116
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 0.093
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3708 SOLG

Coin: [[SOLG-562e45c4]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 92/70=1.31 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +240% (need +50..+300), 1h +240% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.00 (need >=0.82)
- [[Rule F3]] PASS: liq $42,045 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 92/70=1.31 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.63 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 10.784%, max drawdown 0.0%, 30m change 2.116%, first touch neither, hypothetical exit F6_TIME 0.093% → WIN
