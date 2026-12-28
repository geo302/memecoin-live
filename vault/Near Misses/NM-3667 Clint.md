---
near_miss: "NM-3667"
symbol: "Clint"
contract: "0xc98Ad1a9EDCBD81A8aA6eb7446Ef10dD4854c642"
detected_at: "2026-12-22T21:04:09-05:00"
failed_check: "F4"
failed_detail: "buys/sells 91/72=1.26 (need >=2)"
margin_diff: -0.736
margin_diff_pct: -36.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 6.768
max_drawdown_pct: 0.0
chg_30m_pct: 6.768
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 4.654
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3667 Clint

Coin: [[Clint-c98ac642]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 91/72=1.26 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +222% (need +50..+300), 1h +222% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.15 (need >=0.82)
- [[Rule F3]] PASS: liq $41,120 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 91/72=1.26 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.67 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 6.768%, max drawdown 0.0%, 30m change 6.768%, first touch neither, hypothetical exit F6_TIME 4.654% → WIN
