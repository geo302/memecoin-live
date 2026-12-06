---
near_miss: "NM-0088"
symbol: "CookingCat"
contract: "0xC23a2168CFce0E9FA255bb30e504dc5eA1c95898"
detected_at: "2026-12-01T11:20:41-05:00"
failed_check: "F4"
failed_detail: "buys/sells 87/51=1.71 (need >=2)"
margin_diff: -0.294
margin_diff_pct: -14.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 3.002
max_drawdown_pct: 0.0
chg_30m_pct: 3.002
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 0.962
hypothetical_outcome: "WIN"
smart_wallet_count: 19
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0088 CookingCat

Coin: [[CookingCat-c23a5898]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 87/51=1.71 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +51.54% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 1.13 (need >=0.82)
- [[Rule F3]] PASS: liq $33,123 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 87/51=1.71 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.54 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 3.002%, max drawdown 0.0%, 30m change 3.002%, first touch neither, hypothetical exit F6_TIME 0.962% → WIN
