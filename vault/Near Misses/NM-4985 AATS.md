---
near_miss: "NM-4985"
symbol: "AATS"
contract: "0x2Ed6b829A98556A3608Ed4A80dDe3d9802dBc22A"
detected_at: "2026-12-26T03:29:42-05:00"
failed_check: "F4"
failed_detail: "buys/sells 68/49=1.39 (need >=2)"
margin_diff: -0.612
margin_diff_pct: -30.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 44.826
max_drawdown_pct: -10.885
chg_30m_pct: 44.826
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -12.649
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4985 AATS

Coin: [[AATS-2ed6c22a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 68/49=1.39 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +217% (need +50..+300), 1h +217% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $41,959 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 68/49=1.39 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.65 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 44.826%, max drawdown -10.885%, 30m change 44.826%, first touch SL, hypothetical exit STOP -12.649% → LOSS
