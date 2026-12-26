---
near_miss: "NM-4330"
symbol: "VAPOR"
contract: "0xDfA16d7b6ce2e9e1c90db302224860C54Ce35483"
detected_at: "2026-12-24T13:10:04-05:00"
failed_check: "F4"
failed_detail: "buys/sells 66/63=1.05 (need >=2)"
margin_diff: -0.952
margin_diff_pct: -47.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 33.658
max_drawdown_pct: 0.0
chg_30m_pct: 33.658
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 31.011
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4330 VAPOR

Coin: [[VAPOR-dfa15483]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 66/63=1.05 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +180% (need +50..+300), 1h +180% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $39,374 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 66/63=1.05 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.01 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 33.658%, max drawdown 0.0%, 30m change 33.658%, first touch TP, hypothetical exit TP 31.011% → WIN
