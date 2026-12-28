---
near_miss: "NM-3497"
symbol: "Grinch"
contract: "0x400228A40C15AF219cb757f87e404232505964d2"
detected_at: "2026-12-22T09:30:45-05:00"
failed_check: "F4"
failed_detail: "buys/sells 60/55=1.09 (need >=2)"
margin_diff: -0.909
margin_diff_pct: -45.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 32.305
max_drawdown_pct: 0.0
chg_30m_pct: 32.305
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.181
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3497 Grinch

Coin: [[Grinch-400264d2]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 60/55=1.09 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +134% (need +50..+300), 1h +134% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.82 (need >=0.82)
- [[Rule F3]] PASS: liq $33,883 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 60/55=1.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.01 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 32.305%, max drawdown 0.0%, 30m change 32.305%, first touch TP, hypothetical exit TP 19.181% → WIN
