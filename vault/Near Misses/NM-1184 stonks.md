---
near_miss: "NM-1184"
symbol: "stonks"
contract: "0x78854feCEEB745Fa8aa02E203CF61844e7d5C45d"
detected_at: "2026-12-16T18:40:11-05:00"
failed_check: "F4"
failed_detail: "buys/sells 70/61=1.15 (need >=2)"
margin_diff: -0.852
margin_diff_pct: -42.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 43.541
max_drawdown_pct: 0.0
chg_30m_pct: 43.541
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 40.699
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1184 stonks

Coin: [[stonks-7885c45d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 70/61=1.15 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +159% (need +50..+300), 1h +159% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.90 (need >=0.82)
- [[Rule F3]] PASS: liq $32,727 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 70/61=1.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.19 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 43.541%, max drawdown 0.0%, 30m change 43.541%, first touch TP, hypothetical exit TP 40.699% → WIN
