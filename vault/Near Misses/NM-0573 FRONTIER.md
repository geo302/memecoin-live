---
near_miss: "NM-0573"
symbol: "FRONTIER"
contract: "0x754777a3756E8AcDa9A288ab7C2254A33A2a5DEd"
detected_at: "2026-12-13T03:13:23-05:00"
failed_check: "F1"
failed_detail: "5m +479% (need +50..+300), 1h +479% (need <= +3500)"
margin_diff: 179.0
margin_diff_pct: 59.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 14.254
max_drawdown_pct: -4.057
chg_30m_pct: 13.487
tp_before_sl: false
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -5.957
hypothetical_outcome: "LOSS"
smart_wallet_count: 28
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0573 FRONTIER

Coin: [[FRONTIER-75475ded]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +479% (need +50..+300), 1h +479% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +479% (need +50..+300), 1h +479% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $23,333 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 58/29=2.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.83 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 14.254%, max drawdown -4.057%, 30m change 13.487%, first touch neither, hypothetical exit BREAKEVEN -5.957% → LOSS
