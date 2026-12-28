---
near_miss: "NM-1814"
symbol: "DANIEL"
contract: "0x9c20021992c369fa8698C6aa1d0c7B95b73AbD14"
detected_at: "2026-12-18T12:26:40-05:00"
failed_check: "F4"
failed_detail: "buys/sells 86/76=1.13 (need >=2)"
margin_diff: -0.868
margin_diff_pct: -43.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -27.637
chg_30m_pct: -27.637
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -20.23
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1814 DANIEL

Coin: [[DANIEL-9c20bd14]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 86/76=1.13 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +239% (need +50..+300), 1h +239% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $41,219 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 86/76=1.13 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.21 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -27.637%, 30m change -27.637%, first touch SL, hypothetical exit STOP -20.23% → LOSS
