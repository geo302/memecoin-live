---
near_miss: "NM-1928"
symbol: "tism"
contract: "0x1c3fD7fA8A491215eab168022F01833213CFC53c"
detected_at: "2026-12-18T17:54:43-05:00"
failed_check: "F4"
failed_detail: "buys/sells 94/57=1.65 (need >=2)"
margin_diff: -0.351
margin_diff_pct: -17.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -2.7
chg_30m_pct: -2.194
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -4.131
hypothetical_outcome: "LOSS"
smart_wallet_count: 30
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1928 tism

Coin: [[tism-1c3fc53c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 94/57=1.65 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +203% (need +50..+300), 1h +636% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.58 (need >=0.82)
- [[Rule F3]] PASS: liq $26,872 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 94/57=1.65 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.88 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -2.7%, 30m change -2.194%, first touch neither, hypothetical exit F6_TIME -4.131% → LOSS
