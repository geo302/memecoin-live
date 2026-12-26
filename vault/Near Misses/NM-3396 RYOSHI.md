---
near_miss: "NM-3396"
symbol: "RYOSHI"
contract: "0xb85615ad7a123ae7f54c5c29fcb60BB50CCe30dd"
detected_at: "2026-12-22T03:59:51-05:00"
failed_check: "F4"
failed_detail: "buys/sells 75/54=1.39 (need >=2)"
margin_diff: -0.611
margin_diff_pct: -30.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1.413
max_drawdown_pct: -3.925
chg_30m_pct: 1.413
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -0.595
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3396 RYOSHI

Coin: [[RYOSHI-b85630dd]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 75/54=1.39 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +245% (need +50..+300), 1h +245% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $41,179 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 75/54=1.39 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.62 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 1.413%, max drawdown -3.925%, 30m change 1.413%, first touch neither, hypothetical exit F6_TIME -0.595% → LOSS
