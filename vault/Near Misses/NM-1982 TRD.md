---
near_miss: "NM-1982"
symbol: "TRD"
contract: "0xeB82D80F947d7f96755B12b818894095C52E845c"
detected_at: "2026-12-18T20:53:27-05:00"
failed_check: "F4"
failed_detail: "buys/sells 75/68=1.10 (need >=2)"
margin_diff: -0.897
margin_diff_pct: -44.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 13.621
max_drawdown_pct: -1.251
chg_30m_pct: 13.621
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 11.371
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1982 TRD

Coin: [[TRD-eb82845c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 75/68=1.10 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +145% (need +50..+300), 1h +145% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.08 (need >=0.82)
- [[Rule F3]] PASS: liq $36,864 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 75/68=1.10 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.28 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 13.621%, max drawdown -1.251%, 30m change 13.621%, first touch neither, hypothetical exit TIME_30M 11.371% → WIN
