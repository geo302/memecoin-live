---
near_miss: "NM-4827"
symbol: "PEPE++"
contract: "0x3de252c949C4bf4ae49d4dC1d28D83819c8E3D7C"
detected_at: "2026-12-25T19:30:07-05:00"
failed_check: "F4"
failed_detail: "buys/sells 79/59=1.34 (need >=2)"
margin_diff: -0.661
margin_diff_pct: -33.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 25.846
max_drawdown_pct: -10.299
chg_30m_pct: 11.427
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -12.075
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4827 PEPE

Coin: [[PEPE-3de23d7c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 79/59=1.34 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +243% (need +50..+300), 1h +243% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $44,105 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 79/59=1.34 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.55 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 25.846%, max drawdown -10.299%, 30m change 11.427%, first touch SL, hypothetical exit STOP -12.075% → LOSS
