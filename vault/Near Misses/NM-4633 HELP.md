---
near_miss: "NM-4633"
symbol: "HELP"
contract: "0x0395286aE6231874d97dF272f02896F5a2F5f47e"
detected_at: "2026-12-25T06:43:13-05:00"
failed_check: "F4"
failed_detail: "buys/sells 59/47=1.26 (need >=2)"
margin_diff: -0.745
margin_diff_pct: -37.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 33.758
max_drawdown_pct: 0.0
chg_30m_pct: 33.758
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 24.574
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4633 HELP

Coin: [[HELP-0395f47e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 59/47=1.26 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +173% (need +50..+300), 1h +173% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $39,953 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 59/47=1.26 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.38 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 33.758%, max drawdown 0.0%, 30m change 33.758%, first touch TP, hypothetical exit TP 24.574% → WIN
