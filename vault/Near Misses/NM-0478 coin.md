---
near_miss: "NM-0478"
symbol: "パンチ"
contract: "0x3246A760bC441197011F8E65C967191BdaB85673"
detected_at: "2026-12-12T12:53:24-05:00"
failed_check: "F1"
failed_detail: "5m +489% (need +50..+300), 1h +489% (need <= +3500)"
margin_diff: 189.0
margin_diff_pct: 63.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 2.034
max_drawdown_pct: -6.508
chg_30m_pct: 1.935
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -0.084
hypothetical_outcome: "LOSS"
smart_wallet_count: 27
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0478 coin

Coin: [[coin-32465673]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +489% (need +50..+300), 1h +489% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +489% (need +50..+300), 1h +489% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $23,162 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 60/28=2.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.13 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 2.034%, max drawdown -6.508%, 30m change 1.935%, first touch neither, hypothetical exit F6_TIME -0.084% → LOSS
