---
near_miss: "NM-2387"
symbol: "Pincer1"
contract: "0xf0c052BbD1f1153A7f1A3FA65Bd30A352C55F8Ed"
detected_at: "2026-12-19T16:30:28-05:00"
failed_check: "F4"
failed_detail: "buys/sells 96/72=1.33 (need >=2)"
margin_diff: -0.667
margin_diff_pct: -33.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: 0.0
chg_30m_pct: 0.0
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.98
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2387 Pincer1

Coin: [[Pincer1-f0c0f8ed]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 96/72=1.33 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +105% (need +50..+300), 1h +703% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.26 (need >=0.82)
- [[Rule F3]] PASS: liq $28,694 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 96/72=1.33 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.93 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown 0.0%, 30m change 0.0%, first touch neither, hypothetical exit F6_TIME -1.98% → LOSS
