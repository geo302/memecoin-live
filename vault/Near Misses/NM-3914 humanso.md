---
near_miss: "NM-3914"
symbol: "humanso"
contract: "0x8d2E1E5b436B50252FD3A40Cff6180D1Ef8cb5ED"
detected_at: "2026-12-23T12:40:08-05:00"
failed_check: "F4"
failed_detail: "buys/sells 68/58=1.17 (need >=2)"
margin_diff: -0.828
margin_diff_pct: -41.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 21.095
max_drawdown_pct: 0.0
chg_30m_pct: 21.095
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 18.697
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3914 humanso

Coin: [[humanso-8d2eb5ed]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 68/58=1.17 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +119% (need +50..+300), 1h +119% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.97 (need >=0.82)
- [[Rule F3]] PASS: liq $33,612 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 68/58=1.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.32 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 21.095%, max drawdown 0.0%, 30m change 21.095%, first touch neither, hypothetical exit TIME_30M 18.697% → WIN
