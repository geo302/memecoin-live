---
near_miss: "NM-1638"
symbol: "BITTY"
contract: "0xACE28714cBeD93bF58297c3c5a715bee84e5aea5"
detected_at: "2026-12-18T00:45:45-05:00"
failed_check: "F4"
failed_detail: "buys/sells 84/74=1.14 (need >=2)"
margin_diff: -0.865
margin_diff_pct: -43.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 15.809
max_drawdown_pct: -0.816
chg_30m_pct: 15.809
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 13.516
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1638 BITTY

Coin: [[BITTY-ace2aea5]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 84/74=1.14 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +196% (need +50..+300), 1h +196% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.01 (need >=0.82)
- [[Rule F3]] PASS: liq $37,051 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 84/74=1.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.28 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 15.809%, max drawdown -0.816%, 30m change 15.809%, first touch neither, hypothetical exit TIME_30M 13.516% → WIN
