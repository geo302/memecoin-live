---
near_miss: "NM-1712"
symbol: "RoboClaw"
contract: "0xd52494D838C540893C5390f5a0B9593F747eeba3"
detected_at: "2026-12-18T06:21:39-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.32 (need >=0.82)"
margin_diff: -0.497
margin_diff_pct: -60.61
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 36.275
max_drawdown_pct: -44.098
chg_30m_pct: -19.491
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -14.018
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-1712 RoboClaw

Coin: [[RoboClaw-d524eba3]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.32 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +245% (need +50..+300), 1h +245% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.32 (need >=0.82)
- [[Rule F3]] PASS: liq $32,775 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 90/6=15.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 19.32 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 36.275%, max drawdown -44.098%, 30m change -19.491%, first touch SL, hypothetical exit STOP -14.018% → LOSS
