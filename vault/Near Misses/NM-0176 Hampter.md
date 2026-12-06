---
near_miss: "NM-0176"
symbol: "Hampter"
contract: "0x7daBe042C059e7d3792FBF4b8a0307B395CA1777"
detected_at: "2026-12-06T06:33:35-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.60 (need >=0.82)"
margin_diff: -0.217
margin_diff_pct: -26.46
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 3.256
max_drawdown_pct: 0.0
chg_30m_pct: 1.963
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -0.057
hypothetical_outcome: "LOSS"
smart_wallet_count: 50
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-0176 Hampter

Coin: [[Hampter-7dab1777]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.60 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +139% (need +50..+300)
- [[Rule F2]] FAIL: vol1h/liq 0.60 (need >=0.82)
- [[Rule F3]] PASS: liq $21,527 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 90/41=2.20 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.99 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 3.256%, max drawdown 0.0%, 30m change 1.963%, first touch neither, hypothetical exit F6_TIME -0.057% → LOSS
