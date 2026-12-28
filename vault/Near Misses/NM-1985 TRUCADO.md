---
near_miss: "NM-1985"
symbol: "TRUCADO"
contract: "0xF56b94810D5b99397df822F53C1601e03aB2B8EC"
detected_at: "2026-12-18T21:05:54-05:00"
failed_check: "F4"
failed_detail: "buys/sells 74/67=1.10 (need >=2)"
margin_diff: -0.896
margin_diff_pct: -44.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -7.777
chg_30m_pct: -7.777
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -9.603
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1985 TRUCADO

Coin: [[TRUCADO-f56bb8ec]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 74/67=1.10 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +209% (need +50..+300), 1h +209% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $41,321 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 74/67=1.10 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.06 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -7.777%, 30m change -7.777%, first touch neither, hypothetical exit F6_TIME -9.603% → LOSS
