---
near_miss: "NM-4209"
symbol: "PAIR"
contract: "0x0702Bd1Fa0d11934BB6DbA41b09561C6421ff0b4"
detected_at: "2026-12-24T05:53:47-05:00"
failed_check: "F4"
failed_detail: "buys/sells 69/54=1.28 (need >=2)"
margin_diff: -0.722
margin_diff_pct: -36.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 7.838
max_drawdown_pct: 0.0
chg_30m_pct: 7.838
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 5.702
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4209 PAIR

Coin: [[PAIR-0702f0b4]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 69/54=1.28 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +214% (need +50..+300), 1h +214% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $41,782 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 69/54=1.28 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.42 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 7.838%, max drawdown 0.0%, 30m change 7.838%, first touch neither, hypothetical exit F6_TIME 5.702% → WIN
