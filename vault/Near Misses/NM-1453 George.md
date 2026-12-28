---
near_miss: "NM-1453"
symbol: "George"
contract: "0x663e7cc2b3Fd75F620CF87dc82D79560efBCdBD2"
detected_at: "2026-12-17T12:46:50-05:00"
failed_check: "F4"
failed_detail: "buys/sells 70/56=1.25 (need >=2)"
margin_diff: -0.75
margin_diff_pct: -37.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 22.603
max_drawdown_pct: -1.986
chg_30m_pct: 22.603
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.175
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1453 George

Coin: [[George-663edbd2]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 70/56=1.25 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +160% (need +50..+300), 1h +160% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $36,200 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 70/56=1.25 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.35 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 22.603%, max drawdown -1.986%, 30m change 22.603%, first touch TP, hypothetical exit TP 20.175% → WIN
