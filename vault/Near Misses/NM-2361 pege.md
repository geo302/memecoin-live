---
near_miss: "NM-2361"
symbol: "pege"
contract: "0x6cf7dB8C230E0f668a18f15B06cb25Cd0993b212"
detected_at: "2026-12-19T15:13:33-05:00"
failed_check: "F4"
failed_detail: "buys/sells 73/61=1.20 (need >=2)"
margin_diff: -0.803
margin_diff_pct: -40.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 12.648
max_drawdown_pct: 0.0
chg_30m_pct: 4.63
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 2.558
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2361 pege

Coin: [[pege-6cf7b212]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 73/61=1.20 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +205% (need +50..+300), 1h +205% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $40,539 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 73/61=1.20 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.28 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 12.648%, max drawdown 0.0%, 30m change 4.63%, first touch neither, hypothetical exit TIME_30M 2.558% → WIN
