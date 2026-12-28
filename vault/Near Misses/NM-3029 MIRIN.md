---
near_miss: "NM-3029"
symbol: "MIRIN"
contract: "0x33715aBeBDC631CA05b339EC12aE31692A1b0285"
detected_at: "2026-12-21T04:47:36-05:00"
failed_check: "F4"
failed_detail: "buys/sells 82/67=1.22 (need >=2)"
margin_diff: -0.776
margin_diff_pct: -38.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: 0.0
chg_30m_pct: 0.0
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.98
hypothetical_outcome: "LOSS"
smart_wallet_count: 15
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3029 MIRIN

Coin: [[MIRIN-33710285]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 82/67=1.22 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +201% (need +50..+300), 1h +201% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $39,075 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 82/67=1.22 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.39 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown 0.0%, 30m change 0.0%, first touch neither, hypothetical exit F6_TIME -1.98% → LOSS
