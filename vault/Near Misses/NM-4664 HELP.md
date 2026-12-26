---
near_miss: "NM-4664"
symbol: "HELP"
contract: "0x2c769d9D6fEbD32ff0527ae31BBa93e399e1Eaa6"
detected_at: "2026-12-25T08:31:01-05:00"
failed_check: "F4"
failed_detail: "buys/sells 82/61=1.34 (need >=2)"
margin_diff: -0.656
margin_diff_pct: -32.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 11.805
max_drawdown_pct: 0.0
chg_30m_pct: 11.805
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 9.591
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4664 HELP

Coin: [[HELP-2c76eaa6]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 82/61=1.34 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +220% (need +50..+300), 1h +220% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.05 (need >=0.82)
- [[Rule F3]] PASS: liq $42,632 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 82/61=1.34 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.74 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 11.805%, max drawdown 0.0%, 30m change 11.805%, first touch neither, hypothetical exit TIME_30M 9.591% → WIN
