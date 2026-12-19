---
near_miss: "NM-2119"
symbol: "coal"
contract: "0xE559ceC81F071E716a19D9697bF45010170955Ea"
detected_at: "2026-12-19T03:35:29-05:00"
failed_check: "F4"
failed_detail: "buys/sells 115/107=1.07 (need >=2)"
margin_diff: -0.925
margin_diff_pct: -46.25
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
# Near miss NM-2119 coal

Coin: [[coal-e55955ea]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 115/107=1.07 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +233% (need +50..+300), 1h +233% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.36 (need >=0.82)
- [[Rule F3]] PASS: liq $43,247 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 115/107=1.07 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.51 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown 0.0%, 30m change 0.0%, first touch neither, hypothetical exit F6_TIME -1.98% → LOSS
