---
near_miss: "NM-1663"
symbol: "NETWORK"
contract: "0xC3f54e60220b5F8bC9952B0a4cBb328559E4D60e"
detected_at: "2026-12-18T02:35:54-05:00"
failed_check: "F4"
failed_detail: "buys/sells 84/66=1.27 (need >=2)"
margin_diff: -0.727
margin_diff_pct: -36.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -3.453
chg_30m_pct: -1.051
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -3.01
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1663 NETWORK

Coin: [[NETWORK-c3f5d60e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 84/66=1.27 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +272% (need +50..+300), 1h +272% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $41,470 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 84/66=1.27 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.41 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -3.453%, 30m change -1.051%, first touch neither, hypothetical exit F6_TIME -3.01% → LOSS
