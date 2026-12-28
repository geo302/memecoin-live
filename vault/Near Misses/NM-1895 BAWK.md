---
near_miss: "NM-1895"
symbol: "BAWK"
contract: "0xF0FF09C7FDDeaE2CEcc435698ADDf28228879751"
detected_at: "2026-12-18T16:13:55-05:00"
failed_check: "F4"
failed_detail: "buys/sells 91/73=1.25 (need >=2)"
margin_diff: -0.753
margin_diff_pct: -37.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 36.184
max_drawdown_pct: 0.0
chg_30m_pct: 36.184
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 33.487
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1895 BAWK

Coin: [[BAWK-f0ff9751]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 91/73=1.25 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +198% (need +50..+300), 1h +198% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.10 (need >=0.82)
- [[Rule F3]] PASS: liq $38,778 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 91/73=1.25 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.59 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 36.184%, max drawdown 0.0%, 30m change 36.184%, first touch TP, hypothetical exit TP 33.487% → WIN
