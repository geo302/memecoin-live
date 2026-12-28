---
near_miss: "NM-3283"
symbol: "Pilly"
contract: "0x698c48E002002178A7e2448DE59D1E47741781E5"
detected_at: "2026-12-21T21:35:19-05:00"
failed_check: "F4"
failed_detail: "buys/sells 80/68=1.18 (need >=2)"
margin_diff: -0.824
margin_diff_pct: -41.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 18.667
max_drawdown_pct: 0.0
chg_30m_pct: 17.926
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 15.591
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3283 Pilly

Coin: [[Pilly-698c81e5]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 80/68=1.18 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +141% (need +50..+300), 1h +141% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.08 (need >=0.82)
- [[Rule F3]] PASS: liq $34,955 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 80/68=1.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.43 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 18.667%, max drawdown 0.0%, 30m change 17.926%, first touch neither, hypothetical exit TIME_30M 15.591% → WIN
