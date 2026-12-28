---
near_miss: "NM-4615"
symbol: "HELP"
contract: "0xB9BeFAC1b53F4790e06bbE0621beCD5777361215"
detected_at: "2026-12-25T05:32:29-05:00"
failed_check: "F4"
failed_detail: "buys/sells 75/74=1.01 (need >=2)"
margin_diff: -0.986
margin_diff_pct: -49.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 17.807
max_drawdown_pct: 0.0
chg_30m_pct: 17.807
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 15.475
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4615 HELP

Coin: [[HELP-b9be1215]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 75/74=1.01 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +186% (need +50..+300), 1h +186% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.10 (need >=0.82)
- [[Rule F3]] PASS: liq $40,926 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 75/74=1.01 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.13 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 17.807%, max drawdown 0.0%, 30m change 17.807%, first touch neither, hypothetical exit TIME_30M 15.475% → WIN
