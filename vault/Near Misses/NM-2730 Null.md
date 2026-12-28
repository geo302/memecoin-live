---
near_miss: "NM-2730"
symbol: "Null"
contract: "0xe51A12ba5d4f5B93a22Be4D26B2124E668f47ac5"
detected_at: "2026-12-20T10:40:32-05:00"
failed_check: "F4"
failed_detail: "buys/sells 76/69=1.10 (need >=2)"
margin_diff: -0.899
margin_diff_pct: -44.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 24.245
max_drawdown_pct: 0.0
chg_30m_pct: 24.245
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.784
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2730 Null

Coin: [[Null-e51a7ac5]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 76/69=1.10 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +148% (need +50..+300), 1h +148% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.96 (need >=0.82)
- [[Rule F3]] PASS: liq $36,215 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 76/69=1.10 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.16 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 24.245%, max drawdown 0.0%, 30m change 24.245%, first touch TP, hypothetical exit TP 21.784% → WIN
