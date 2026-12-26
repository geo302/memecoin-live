---
near_miss: "NM-0630"
symbol: "ORDILINK"
contract: "0x5c54094d44fF71AFAD13F62cC17665a9242c5C30"
detected_at: "2026-12-13T12:05:52-05:00"
failed_check: "F4"
failed_detail: "buys/sells 89/56=1.59 (need >=2)"
margin_diff: -0.411
margin_diff_pct: -20.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.463
max_drawdown_pct: -0.927
chg_30m_pct: -0.556
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -2.525
hypothetical_outcome: "LOSS"
smart_wallet_count: 25
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0630 ORDILINK

Coin: [[ORDILINK-5c545c30]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 89/56=1.59 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +162% (need +50..+300), 1h +596% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.85 (need >=0.82)
- [[Rule F3]] PASS: liq $25,181 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 89/56=1.59 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.03 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.463%, max drawdown -0.927%, 30m change -0.556%, first touch neither, hypothetical exit F6_TIME -2.525% → LOSS
