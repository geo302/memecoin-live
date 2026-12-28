---
near_miss: "NM-5421"
symbol: "RushWorld"
contract: "0x242CDbCe584Cb301f7b0747b1308eEeBBBf25dD6"
detected_at: "2026-12-27T17:30:36-05:00"
failed_check: "F4"
failed_detail: "buys/sells 121/77=1.57 (need >=2)"
margin_diff: -0.429
margin_diff_pct: -21.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 12.645
max_drawdown_pct: -24.276
chg_30m_pct: 12.645
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -25.776
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-5421 RushWorld

Coin: [[RushWorld-242c5dd6]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 121/77=1.57 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +248% (need +50..+300), 1h +248% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.29 (need >=0.82)
- [[Rule F3]] PASS: liq $44,453 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 121/77=1.57 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.44 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 12.645%, max drawdown -24.276%, 30m change 12.645%, first touch SL, hypothetical exit STOP -25.776% → LOSS
