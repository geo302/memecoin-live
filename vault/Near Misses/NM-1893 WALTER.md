---
near_miss: "NM-1893"
symbol: "WALTER"
contract: "0x91FE451b025E3cF26D7d4aa0A3150F178c4a477d"
detected_at: "2026-12-18T16:10:05-05:00"
failed_check: "F4"
failed_detail: "buys/sells 82/63=1.30 (need >=2)"
margin_diff: -0.698
margin_diff_pct: -34.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 19.175
max_drawdown_pct: 0.0
chg_30m_pct: 19.175
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 16.815
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1893 WALTER

Coin: [[WALTER-91fe477d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 82/63=1.30 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +206% (need +50..+300), 1h +206% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $39,323 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 82/63=1.30 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.54 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 19.175%, max drawdown 0.0%, 30m change 19.175%, first touch neither, hypothetical exit TIME_30M 16.815% → WIN
