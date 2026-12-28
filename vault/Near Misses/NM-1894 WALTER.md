---
near_miss: "NM-1894"
symbol: "WALTER"
contract: "0x693ca093B46A60507F67F2eFfE440569B9372E67"
detected_at: "2026-12-18T16:13:22-05:00"
failed_check: "F4"
failed_detail: "buys/sells 87/54=1.61 (need >=2)"
margin_diff: -0.389
margin_diff_pct: -19.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1.139
max_drawdown_pct: -6.486
chg_30m_pct: -1.753
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -3.698
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1894 WALTER

Coin: [[WALTER-693c2e67]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 87/54=1.61 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +256% (need +50..+300), 1h +624% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.43 (need >=0.82)
- [[Rule F3]] PASS: liq $26,136 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 87/54=1.61 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.65 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 1.139%, max drawdown -6.486%, 30m change -1.753%, first touch neither, hypothetical exit F6_TIME -3.698% → LOSS
