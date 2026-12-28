---
near_miss: "NM-1665"
symbol: "pixel"
contract: "0x44677172dBccCC853c4dAF5ad03a5CA33e5B6ea2"
detected_at: "2026-12-18T02:44:08-05:00"
failed_check: "F4"
failed_detail: "buys/sells 86/69=1.25 (need >=2)"
margin_diff: -0.754
margin_diff_pct: -37.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -2.772
chg_30m_pct: -2.772
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -4.697
hypothetical_outcome: "LOSS"
smart_wallet_count: 20
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1665 pixel

Coin: [[pixel-44676ea2]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 86/69=1.25 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +236% (need +50..+300), 1h +236% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $39,414 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 86/69=1.25 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.43 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -2.772%, 30m change -2.772%, first touch neither, hypothetical exit F6_TIME -4.697% → LOSS
