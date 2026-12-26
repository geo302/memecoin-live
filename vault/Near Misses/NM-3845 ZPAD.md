---
near_miss: "NM-3845"
symbol: "ZPAD"
contract: "0xd28536D9d3E5ed94f8871e87D368a5D3BC9a34D5"
detected_at: "2026-12-23T08:11:46-05:00"
failed_check: "F4"
failed_detail: "buys/sells 76/71=1.07 (need >=2)"
margin_diff: -0.93
margin_diff_pct: -46.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -5.841
chg_30m_pct: -5.841
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -7.705
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3845 ZPAD

Coin: [[ZPAD-d28534d5]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 76/71=1.07 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +172% (need +50..+300), 1h +172% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $37,792 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 76/71=1.07 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.08 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [top10 24.0%, hp no; not reported (non-blocking): GoPlus taxes]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -5.841%, 30m change -5.841%, first touch neither, hypothetical exit F6_TIME -7.705% → LOSS
