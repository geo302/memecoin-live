---
near_miss: "NM-1124"
symbol: "RAGNAR"
contract: "0x4bA3122788DE3DA419388653D5038751a718469f"
detected_at: "2026-12-16T14:01:44-05:00"
failed_check: "F4"
failed_detail: "buys/sells 68/61=1.11 (need >=2)"
margin_diff: -0.885
margin_diff_pct: -44.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 21.652
max_drawdown_pct: 0.0
chg_30m_pct: 17.039
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.243
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1124 RAGNAR

Coin: [[RAGNAR-4ba3469f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 68/61=1.11 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +167% (need +50..+300), 1h +167% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $32,938 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 68/61=1.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.1 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 21.652%, max drawdown 0.0%, 30m change 17.039%, first touch TP, hypothetical exit TP 19.243% → WIN
