---
near_miss: "NM-2485"
symbol: "LOLCOIN"
contract: "0x83F88268ADca04441c298C83a78A1b18602261c5"
detected_at: "2026-12-19T21:36:32-05:00"
failed_check: "F4"
failed_detail: "buys/sells 120/94=1.28 (need >=2)"
margin_diff: -0.723
margin_diff_pct: -36.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 20.44
max_drawdown_pct: 0.0
chg_30m_pct: 20.44
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 18.056
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2485 LOLCOIN

Coin: [[LOLCOIN-83f861c5]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 120/94=1.28 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +247% (need +50..+300), 1h +788% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.85 (need >=0.82)
- [[Rule F3]] PASS: liq $30,070 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 120/94=1.28 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.4 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 20.44%, max drawdown 0.0%, 30m change 20.44%, first touch neither, hypothetical exit TIME_30M 18.056% → WIN
