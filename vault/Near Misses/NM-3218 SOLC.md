---
near_miss: "NM-3218"
symbol: "SOLC"
contract: "0x6F1c718cFeFAa87320D8fd28277E3Aeb205577cB"
detected_at: "2026-12-21T16:44:28-05:00"
failed_check: "F4"
failed_detail: "buys/sells 73/61=1.20 (need >=2)"
margin_diff: -0.803
margin_diff_pct: -40.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 53.236
max_drawdown_pct: 0.0
chg_30m_pct: 53.236
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 29.738
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3218 SOLC

Coin: [[SOLC-6f1c77cb]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 73/61=1.20 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +160% (need +50..+300), 1h +160% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.00 (need >=0.82)
- [[Rule F3]] PASS: liq $35,679 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 73/61=1.20 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.39 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 53.236%, max drawdown 0.0%, 30m change 53.236%, first touch TP, hypothetical exit TP 29.738% → WIN
