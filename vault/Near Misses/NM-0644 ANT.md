---
near_miss: "NM-0644"
symbol: "ANT"
contract: "0xCEf9c856b15705a8dA092a09a5aEC9355a086A98"
detected_at: "2026-12-13T14:14:27-05:00"
failed_check: "F4"
failed_detail: "buys/sells 87/50=1.74 (need >=2)"
margin_diff: -0.26
margin_diff_pct: -13.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.442
max_drawdown_pct: -6.549
chg_30m_pct: 0.088
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.893
hypothetical_outcome: "LOSS"
smart_wallet_count: 21
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0644 ANT

Coin: [[ANT-cef96a98]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 87/50=1.74 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +194% (need +50..+300), 1h +625% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.54 (need >=0.82)
- [[Rule F3]] PASS: liq $25,851 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 87/50=1.74 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.02 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.442%, max drawdown -6.549%, 30m change 0.088%, first touch neither, hypothetical exit F6_TIME -1.893% → LOSS
