---
near_miss: "NM-3931"
symbol: "INCLUSION"
contract: "0xB3Ead51167d053BBd166d3e43DaFe19De370c937"
detected_at: "2026-12-23T13:40:25-05:00"
failed_check: "F4"
failed_detail: "buys/sells 87/71=1.23 (need >=2)"
margin_diff: -0.775
margin_diff_pct: -38.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -10.763
chg_30m_pct: -7.384
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -12.53
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3931 INCLUSION

Coin: [[INCLUSION-b3eac937]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 87/71=1.23 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +265% (need +50..+300), 1h +265% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.98 (need >=0.82)
- [[Rule F3]] PASS: liq $43,402 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 87/71=1.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.43 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -10.763%, 30m change -7.384%, first touch SL, hypothetical exit STOP -12.53% → LOSS
