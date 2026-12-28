---
near_miss: "NM-4327"
symbol: "HiuHiu"
contract: "0xE4d8723FE99d90e9A266e5DBA4D7363405E2b0E3"
detected_at: "2026-12-24T12:59:59-05:00"
failed_check: "F4"
failed_detail: "buys/sells 58/52=1.12 (need >=2)"
margin_diff: -0.885
margin_diff_pct: -44.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 44.704
max_drawdown_pct: 0.0
chg_30m_pct: 44.704
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 41.839
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4327 HiuHiu

Coin: [[HiuHiu-e4d8b0e3]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 58/52=1.12 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +132% (need +50..+300), 1h +132% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $35,971 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 58/52=1.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.18 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 44.704%, max drawdown 0.0%, 30m change 44.704%, first touch TP, hypothetical exit TP 41.839% → WIN
