---
near_miss: "NM-0493"
symbol: "Punch"
contract: "0x4D5D7CD294333BD4eCD7FA302f84375aacD76EC5"
detected_at: "2026-12-12T14:53:46-05:00"
failed_check: "F1"
failed_detail: "5m +520% (need +50..+300), 1h +520% (need <= +3500)"
margin_diff: 220.0
margin_diff_pct: 73.33
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.418
max_drawdown_pct: -3.421
chg_30m_pct: -0.45
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -2.421
hypothetical_outcome: "LOSS"
smart_wallet_count: 29
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0493 Punch

Coin: [[Punch-4d5d6ec5]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +520% (need +50..+300), 1h +520% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +520% (need +50..+300), 1h +520% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $23,661 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 59/29=2.03 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.96 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.418%, max drawdown -3.421%, 30m change -0.45%, first touch neither, hypothetical exit F6_TIME -2.421% → LOSS
