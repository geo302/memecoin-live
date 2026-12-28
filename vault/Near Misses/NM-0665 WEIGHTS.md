---
near_miss: "NM-0665"
symbol: "WEIGHTS"
contract: "0x1246098fc57A1eedA02a0D16f61aEbAE52cE6E1e"
detected_at: "2026-12-13T22:34:31-05:00"
failed_check: "F4"
failed_detail: "buys/sells 84/44=1.91 (need >=2)"
margin_diff: -0.091
margin_diff_pct: -4.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1.594
max_drawdown_pct: -6.554
chg_30m_pct: -6.377
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -8.231
hypothetical_outcome: "LOSS"
smart_wallet_count: 27
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0665 WEIGHTS

Coin: [[WEIGHTS-12466e1e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 84/44=1.91 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +208% (need +50..+300), 1h +628% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.47 (need >=0.82)
- [[Rule F3]] PASS: liq $25,792 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 84/44=1.91 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.29 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 1.594%, max drawdown -6.554%, 30m change -6.377%, first touch neither, hypothetical exit F6_TIME -8.231% → LOSS
