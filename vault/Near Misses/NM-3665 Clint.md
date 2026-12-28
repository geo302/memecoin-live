---
near_miss: "NM-3665"
symbol: "Clint"
contract: "0xdD1Ae68ffD732A2D542703DcBFD31f299de623AB"
detected_at: "2026-12-22T20:57:13-05:00"
failed_check: "F4"
failed_detail: "buys/sells 68/55=1.24 (need >=2)"
margin_diff: -0.764
margin_diff_pct: -38.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1.09
max_drawdown_pct: 0.0
chg_30m_pct: 1.09
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -0.911
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3665 Clint

Coin: [[Clint-dd1a23ab]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 68/55=1.24 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +238% (need +50..+300), 1h +238% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.90 (need >=0.82)
- [[Rule F3]] PASS: liq $41,988 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 68/55=1.24 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.37 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 1.09%, max drawdown 0.0%, 30m change 1.09%, first touch neither, hypothetical exit F6_TIME -0.911% → LOSS
