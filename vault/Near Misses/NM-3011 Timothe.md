---
near_miss: "NM-3011"
symbol: "Timothée"
contract: "0x07De216770d73fD06e6b9bC01a434A6aC133273a"
detected_at: "2026-12-21T02:20:07-05:00"
failed_check: "F4"
failed_detail: "buys/sells 79/65=1.22 (need >=2)"
margin_diff: -0.785
margin_diff_pct: -39.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -2.107
chg_30m_pct: -2.107
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -4.046
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3011 Timothe

Coin: [[Timothe-07de273a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 79/65=1.22 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +208% (need +50..+300), 1h +208% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.98 (need >=0.82)
- [[Rule F3]] PASS: liq $40,048 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 79/65=1.22 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.41 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -2.107%, 30m change -2.107%, first touch neither, hypothetical exit F6_TIME -4.046% → LOSS
