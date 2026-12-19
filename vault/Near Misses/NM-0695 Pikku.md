---
near_miss: "NM-0695"
symbol: "Pikku"
contract: "0xb1B2BAa3a1B1b6C3cedd7B5B4dB7a7951Fb55804"
detected_at: "2026-12-14T03:06:38-05:00"
failed_check: "F4"
failed_detail: "buys/sells 85/44=1.93 (need >=2)"
margin_diff: -0.068
margin_diff_pct: -3.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -5.934
chg_30m_pct: -0.96
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -2.921
hypothetical_outcome: "LOSS"
smart_wallet_count: 28
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0695 Pikku

Coin: [[Pikku-b1b25804]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 85/44=1.93 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +208% (need +50..+300), 1h +632% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.52 (need >=0.82)
- [[Rule F3]] PASS: liq $26,129 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 85/44=1.93 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.38 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -5.934%, 30m change -0.96%, first touch neither, hypothetical exit F6_TIME -2.921% → LOSS
