---
near_miss: "NM-5400"
symbol: "Hedwig"
contract: "0x8d3C8DDE092F51a6150a69830F7740A8e6bfba70"
detected_at: "2026-12-27T10:06:57-05:00"
failed_check: "F4"
failed_detail: "buys/sells 73/53=1.38 (need >=2)"
margin_diff: -0.623
margin_diff_pct: -31.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 19.385
max_drawdown_pct: 0.0
chg_30m_pct: 19.385
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 17.021
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-5400 Hedwig

Coin: [[Hedwig-8d3cba70]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 73/53=1.38 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +183% (need +50..+300), 1h +183% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.05 (need >=0.82)
- [[Rule F3]] PASS: liq $40,287 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 73/53=1.38 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.81 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 19.385%, max drawdown 0.0%, 30m change 19.385%, first touch neither, hypothetical exit TIME_30M 17.021% → WIN
