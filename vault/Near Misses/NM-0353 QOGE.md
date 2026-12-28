---
near_miss: "NM-0353"
symbol: "QOGE"
contract: "0x57B2E6C8583b6950ecd1752a62e4a2D2b501C676"
detected_at: "2026-12-10T00:36:36-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.60 (need >=0.82)"
margin_diff: -0.22
margin_diff_pct: -26.83
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.356
max_drawdown_pct: 0.0
chg_30m_pct: 0.356
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.632
hypothetical_outcome: "LOSS"
smart_wallet_count: 43
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-0353 QOGE

Coin: [[QOGE-57b2c676]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.60 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +106% (need +50..+300), 1h +279% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.60 (need >=0.82)
- [[Rule F3]] PASS: liq $23,087 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 94/46=2.04 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.69 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.356%, max drawdown 0.0%, 30m change 0.356%, first touch neither, hypothetical exit F6_TIME -1.632% → LOSS
