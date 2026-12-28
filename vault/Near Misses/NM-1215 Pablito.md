---
near_miss: "NM-1215"
symbol: "Pablito"
contract: "0x67C7d3110526Fd0DB11603aEf901f8503DcCf38b"
detected_at: "2026-12-16T21:10:16-05:00"
failed_check: "F4"
failed_detail: "buys/sells 87/69=1.26 (need >=2)"
margin_diff: -0.739
margin_diff_pct: -36.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 4.926
max_drawdown_pct: -6.229
chg_30m_pct: -3.001
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -4.922
hypothetical_outcome: "LOSS"
smart_wallet_count: 21
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1215 Pablito

Coin: [[Pablito-67c7f38b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 87/69=1.26 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +238% (need +50..+300), 1h +238% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $38,419 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 87/69=1.26 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.46 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 4.926%, max drawdown -6.229%, 30m change -3.001%, first touch neither, hypothetical exit F6_TIME -4.922% → LOSS
