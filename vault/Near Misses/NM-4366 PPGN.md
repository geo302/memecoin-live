---
near_miss: "NM-4366"
symbol: "PPGN"
contract: "0x0B847D78a14DBb491eADa7a6883659c23858266c"
detected_at: "2026-12-24T15:13:56-05:00"
failed_check: "F4"
failed_detail: "buys/sells 79/69=1.14 (need >=2)"
margin_diff: -0.855
margin_diff_pct: -42.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 38.861
max_drawdown_pct: 0.0
chg_30m_pct: 38.861
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 34.394
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4366 PPGN

Coin: [[PPGN-0b84266c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 79/69=1.14 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +178% (need +50..+300), 1h +178% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.12 (need >=0.82)
- [[Rule F3]] PASS: liq $38,342 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 79/69=1.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.41 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 38.861%, max drawdown 0.0%, 30m change 38.861%, first touch TP, hypothetical exit TP 34.394% → WIN
