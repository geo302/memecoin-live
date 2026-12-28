---
near_miss: "NM-1509"
symbol: "AssCoin"
contract: "0xE5a03eD765aed5Ad8c84AD49B31c8CBcC0a93628"
detected_at: "2026-12-17T16:03:44-05:00"
failed_check: "F4"
failed_detail: "buys/sells 88/81=1.09 (need >=2)"
margin_diff: -0.914
margin_diff_pct: -45.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 16.352
max_drawdown_pct: 0.0
chg_30m_pct: 15.22
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 12.939
hypothetical_outcome: "WIN"
smart_wallet_count: 17
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1509 AssCoin

Coin: [[AssCoin-e5a03628]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 88/81=1.09 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +184% (need +50..+300), 1h +184% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.13 (need >=0.82)
- [[Rule F3]] PASS: liq $37,759 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 88/81=1.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.31 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 16.352%, max drawdown 0.0%, 30m change 15.22%, first touch neither, hypothetical exit TIME_30M 12.939% → WIN
