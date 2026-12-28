---
near_miss: "NM-2660"
symbol: "FuckDario"
contract: "0x349C9b2956B24CdaF5a949541E135290262f55b5"
detected_at: "2026-12-20T06:59:57-05:00"
failed_check: "F4"
failed_detail: "buys/sells 72/58=1.24 (need >=2)"
margin_diff: -0.759
margin_diff_pct: -37.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 7.847
max_drawdown_pct: 0.0
chg_30m_pct: 7.847
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 5.711
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2660 FuckDario

Coin: [[FuckDario-349c55b5]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 72/58=1.24 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +173% (need +50..+300), 1h +173% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $38,575 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 72/58=1.24 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.38 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 7.847%, max drawdown 0.0%, 30m change 7.847%, first touch neither, hypothetical exit F6_TIME 5.711% → WIN
