---
near_miss: "NM-0987"
symbol: "nobody"
contract: "0x5752a05c6fCA2c3a295F0418cd93940310f62983"
detected_at: "2026-12-16T02:29:30-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/64=1.27 (need >=2)"
margin_diff: -0.734
margin_diff_pct: -36.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 2.646
max_drawdown_pct: -2.917
chg_30m_pct: -2.917
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -4.84
hypothetical_outcome: "LOSS"
smart_wallet_count: 34
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0987 nobody

Coin: [[nobody-57522983]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/64=1.27 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +182% (need +50..+300), 1h +182% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $35,170 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/64=1.27 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.36 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 2.646%, max drawdown -2.917%, 30m change -2.917%, first touch neither, hypothetical exit F6_TIME -4.84% → LOSS
