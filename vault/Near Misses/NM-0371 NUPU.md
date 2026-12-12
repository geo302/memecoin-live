---
near_miss: "NM-0371"
symbol: "NUPU"
contract: "0x2C59e3F67CAb32f175EDb748d3288AaE09DF44a0"
detected_at: "2026-12-10T04:35:09-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.78 (need >=0.82)"
margin_diff: -0.038
margin_diff_pct: -4.63
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1.315
max_drawdown_pct: 0.0
chg_30m_pct: 1.315
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -0.692
hypothetical_outcome: "LOSS"
smart_wallet_count: 42
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-0371 NUPU

Coin: [[NUPU-2c5944a0]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.78 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +60.48% (need +50..+300), 1h +264% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.78 (need >=0.82)
- [[Rule F3]] PASS: liq $22,335 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 103/49=2.10 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.99 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 1.315%, max drawdown 0.0%, 30m change 1.315%, first touch neither, hypothetical exit F6_TIME -0.692% → LOSS
