---
near_miss: "NM-1130"
symbol: "SOULJA"
contract: "0xa2FD54AB8e096344837Af373817298B4a03B2b0e"
detected_at: "2026-12-16T14:21:56-05:00"
failed_check: "F4"
failed_detail: "buys/sells 73/64=1.14 (need >=2)"
margin_diff: -0.859
margin_diff_pct: -42.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 65.5
max_drawdown_pct: 0.0
chg_30m_pct: 52.861
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 62.222
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1130 SOULJA

Coin: [[SOULJA-a2fd2b0e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 73/64=1.14 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +132% (need +50..+300), 1h +132% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.00 (need >=0.82)
- [[Rule F3]] PASS: liq $30,757 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 73/64=1.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.28 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 65.5%, max drawdown 0.0%, 30m change 52.861%, first touch TP, hypothetical exit TP 62.222% → WIN
