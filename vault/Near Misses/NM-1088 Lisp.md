---
near_miss: "NM-1088"
symbol: "Lisp"
contract: "0x9088971272920BE11EF222C4F3010a48EA7e91d8"
detected_at: "2026-12-16T11:21:13-05:00"
failed_check: "F4"
failed_detail: "buys/sells 79/70=1.13 (need >=2)"
margin_diff: -0.871
margin_diff_pct: -43.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 18.153
max_drawdown_pct: 0.0
chg_30m_pct: 12.341
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 10.116
hypothetical_outcome: "WIN"
smart_wallet_count: 30
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1088 Lisp

Coin: [[Lisp-908891d8]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 79/70=1.13 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +154% (need +50..+300), 1h +154% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.99 (need >=0.82)
- [[Rule F3]] PASS: liq $31,544 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 79/70=1.13 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.25 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 18.153%, max drawdown 0.0%, 30m change 12.341%, first touch neither, hypothetical exit TIME_30M 10.116% → WIN
