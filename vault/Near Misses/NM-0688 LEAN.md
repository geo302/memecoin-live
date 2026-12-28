---
near_miss: "NM-0688"
symbol: "LEAN"
contract: "0xabe0D19f5CD2662cd91B41e09552191712e9b30E"
detected_at: "2026-12-14T02:23:29-05:00"
failed_check: "F4"
failed_detail: "buys/sells 87/45=1.93 (need >=2)"
margin_diff: -0.067
margin_diff_pct: -3.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.179
max_drawdown_pct: 0.0
chg_30m_pct: 0.179
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.805
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0688 LEAN

Coin: [[LEAN-abe0b30e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 87/45=1.93 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +260% (need +50..+300), 1h +613% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.51 (need >=0.82)
- [[Rule F3]] PASS: liq $25,765 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 87/45=1.93 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.37 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.179%, max drawdown 0.0%, 30m change 0.179%, first touch neither, hypothetical exit F6_TIME -1.805% → LOSS
