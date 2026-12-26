---
near_miss: "NM-5010"
symbol: "Freenet"
contract: "0x7FCec0497F4314F33DA468917E02d129a42aF28E"
detected_at: "2026-12-26T04:59:40-05:00"
failed_check: "F4"
failed_detail: "buys/sells 77/58=1.33 (need >=2)"
margin_diff: -0.672
margin_diff_pct: -33.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -8.8
chg_30m_pct: -8.8
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -10.606
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-5010 Freenet

Coin: [[Freenet-7fcef28e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 77/58=1.33 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +241% (need +50..+300), 1h +241% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $43,308 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 77/58=1.33 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.55 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -8.8%, 30m change -8.8%, first touch neither, hypothetical exit F6_TIME -10.606% → LOSS
