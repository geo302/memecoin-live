---
near_miss: "NM-0653"
symbol: "MOUSE"
contract: "0xc01489E2c11b089e792a3552C9D02B8aFAA3fc3D"
detected_at: "2026-12-13T17:44:33-05:00"
failed_check: "F4"
failed_detail: "buys/sells 87/49=1.78 (need >=2)"
margin_diff: -0.224
margin_diff_pct: -11.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -14.68
chg_30m_pct: -14.68
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -16.37
hypothetical_outcome: "LOSS"
smart_wallet_count: 26
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0653 MOUSE

Coin: [[MOUSE-c014fc3d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 87/49=1.78 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +96.38% (need +50..+300), 1h +634% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.70 (need >=0.82)
- [[Rule F3]] PASS: liq $25,928 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 87/49=1.78 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.25 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -14.68%, 30m change -14.68%, first touch SL, hypothetical exit STOP -16.37% → LOSS
