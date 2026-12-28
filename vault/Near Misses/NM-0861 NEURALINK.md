---
near_miss: "NM-0861"
symbol: "NEURALINK"
contract: "0x7Fdbce88176e203d39D9c4126CEac80936148F09"
detected_at: "2026-12-15T16:47:37-05:00"
failed_check: "F4"
failed_detail: "buys/sells 82/69=1.19 (need >=2)"
margin_diff: -0.812
margin_diff_pct: -40.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 10.505
max_drawdown_pct: 0.0
chg_30m_pct: 10.505
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 8.317
hypothetical_outcome: "WIN"
smart_wallet_count: 13
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0861 NEURALINK

Coin: [[NEURALINK-7fdb8f09]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 82/69=1.19 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +181% (need +50..+300), 1h +181% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] PASS: liq $35,424 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 82/69=1.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.3 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 10.505%, max drawdown 0.0%, 30m change 10.505%, first touch neither, hypothetical exit F6_TIME 8.317% → WIN
