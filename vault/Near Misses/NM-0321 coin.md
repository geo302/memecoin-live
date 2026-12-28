---
near_miss: "NM-0321"
symbol: "你好"
contract: "0xd67B8e4E570488969384729B946D2d1D83745777"
detected_at: "2026-12-09T08:24:03-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.64 (need >=0.82)"
margin_diff: -0.175
margin_diff_pct: -21.34
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 6.263
max_drawdown_pct: 0.0
chg_30m_pct: 6.263
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 4.159
hypothetical_outcome: "WIN"
smart_wallet_count: 23
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0321 coin

Coin: [[coin-d67b5777]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.64 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +108% (need +50..+300), 1h +231% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.64 (need >=0.82)
- [[Rule F3]] PASS: liq $21,525 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 92/44=2.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.83 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 6.263%, max drawdown 0.0%, 30m change 6.263%, first touch neither, hypothetical exit F6_TIME 4.159% → WIN
