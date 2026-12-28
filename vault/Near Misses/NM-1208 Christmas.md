---
near_miss: "NM-1208"
symbol: "Christmas"
contract: "0x2C766A98f1075bA529b51041BAEdbf3c6b499b79"
detected_at: "2026-12-16T20:34:34-05:00"
failed_check: "F4"
failed_detail: "buys/sells 101/93=1.09 (need >=2)"
margin_diff: -0.914
margin_diff_pct: -45.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -6.372
chg_30m_pct: -6.372
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -8.226
hypothetical_outcome: "LOSS"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1208 Christmas

Coin: [[Christmas-2c769b79]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 101/93=1.09 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +275% (need +50..+300), 1h +275% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $40,218 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 101/93=1.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.11 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -6.372%, 30m change -6.372%, first touch neither, hypothetical exit F6_TIME -8.226% → LOSS
