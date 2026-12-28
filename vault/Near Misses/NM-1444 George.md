---
near_miss: "NM-1444"
symbol: "George"
contract: "0xa42e250B54C85f919dBf603449eD148D68936f00"
detected_at: "2026-12-17T12:13:02-05:00"
failed_check: "F4"
failed_detail: "buys/sells 72/63=1.14 (need >=2)"
margin_diff: -0.857
margin_diff_pct: -42.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 16.267
max_drawdown_pct: -12.106
chg_30m_pct: 16.204
tp_before_sl: false
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -13.846
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1444 George

Coin: [[George-a42e6f00]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 72/63=1.14 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +181% (need +50..+300), 1h +181% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $37,787 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 72/63=1.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.12 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 16.267%, max drawdown -12.106%, 30m change 16.204%, first touch SL, hypothetical exit BREAKEVEN -13.846% → LOSS
