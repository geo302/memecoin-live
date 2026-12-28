---
near_miss: "NM-5162"
symbol: "AGTC"
contract: "0x465E32270571A899532af593EEd874e436e91bA3"
detected_at: "2026-12-26T14:02:45-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.41 (need >=0.82)"
margin_diff: -0.41
margin_diff_pct: -50.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -33.261
chg_30m_pct: -33.2
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -14.84
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-5162 AGTC

Coin: [[AGTC-465e1ba3]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.41 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +138% (need +50..+300), 1h +138% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.41 (need >=0.82)
- [[Rule F3]] PASS: liq $25,784 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 70/26=2.69 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.8 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -33.261%, 30m change -33.2%, first touch SL, hypothetical exit STOP -14.84% → LOSS
