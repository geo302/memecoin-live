---
near_miss: "NM-3013"
symbol: "Timothée"
contract: "0x8A83600f8ad11E91495c7c043A798A4a9d0229ee"
detected_at: "2026-12-21T02:30:05-05:00"
failed_check: "F4"
failed_detail: "buys/sells 77/65=1.18 (need >=2)"
margin_diff: -0.815
margin_diff_pct: -40.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -18.768
chg_30m_pct: -18.768
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -20.377
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3013 Timothe

Coin: [[Timothe-8a8329ee]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 77/65=1.18 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +258% (need +50..+300), 1h +258% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $43,278 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 77/65=1.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.22 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -18.768%, 30m change -18.768%, first touch SL, hypothetical exit STOP -20.377% → LOSS
