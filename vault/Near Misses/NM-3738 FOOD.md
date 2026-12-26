---
near_miss: "NM-3738"
symbol: "FOOD"
contract: "0xFB0e8eB60a3AE9fbf9523b6f3928217Cc4816973"
detected_at: "2026-12-23T01:19:53-05:00"
failed_check: "F4"
failed_detail: "buys/sells 68/56=1.21 (need >=2)"
margin_diff: -0.786
margin_diff_pct: -39.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 50.866
max_drawdown_pct: 0.0
chg_30m_pct: 30.892
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 47.878
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3738 FOOD

Coin: [[FOOD-fb0e6973]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 68/56=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +163% (need +50..+300), 1h +163% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $37,135 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 68/56=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.26 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 50.866%, max drawdown 0.0%, 30m change 30.892%, first touch TP, hypothetical exit TP 47.878% → WIN
