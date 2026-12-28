---
near_miss: "NM-0599"
symbol: "BEAT"
contract: "0xA15f19Aee1D2610b046412eBff54083f47cFc9Bd"
detected_at: "2026-12-13T07:35:40-05:00"
failed_check: "F1"
failed_detail: "5m +538% (need +50..+300), 1h +538% (need <= +3500)"
margin_diff: 238.0
margin_diff_pct: 79.33
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 6.263
max_drawdown_pct: -2.323
chg_30m_pct: -2.323
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -4.257
hypothetical_outcome: "LOSS"
smart_wallet_count: 30
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0599 BEAT

Coin: [[BEAT-a15fc9bd]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +538% (need +50..+300), 1h +538% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +538% (need +50..+300), 1h +538% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.02 (need >=0.82)
- [[Rule F3]] PASS: liq $24,143 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 70/35=2.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.02 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 6.263%, max drawdown -2.323%, 30m change -2.323%, first touch neither, hypothetical exit F6_TIME -4.257% → LOSS
