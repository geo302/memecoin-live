---
near_miss: "NM-0320"
symbol: "你好"
contract: "0xb6D730a22f88A725c1b383186B8B9830E5EA5777"
detected_at: "2026-12-09T08:15:47-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.63 (need >=0.82)"
margin_diff: -0.19
margin_diff_pct: -23.17
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1.826
max_drawdown_pct: 0.0
chg_30m_pct: 1.826
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -0.19
hypothetical_outcome: "LOSS"
smart_wallet_count: 15
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-0320 coin

Coin: [[coin-b6d75777]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.63 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +95.64% (need +50..+300), 1h +287% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.63 (need >=0.82)
- [[Rule F3]] PASS: liq $23,327 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 96/46=2.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.8 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 1.826%, max drawdown 0.0%, 30m change 1.826%, first touch neither, hypothetical exit F6_TIME -0.19% → LOSS
