---
near_miss: "NM-0776"
symbol: "ORIGAMI"
contract: "0x410A7fac3a5E8fd664EE446CB007c5c33A9f8B2f"
detected_at: "2026-12-15T09:34:54-05:00"
failed_check: "F4"
failed_detail: "buys/sells 91/87=1.05 (need >=2)"
margin_diff: -0.954
margin_diff_pct: -47.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -3.648
chg_30m_pct: -3.648
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -5.556
hypothetical_outcome: "LOSS"
smart_wallet_count: 18
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0776 ORIGAMI

Coin: [[ORIGAMI-410a8b2f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 91/87=1.05 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +178% (need +50..+300), 1h +178% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.05 (need >=0.82)
- [[Rule F3]] PASS: liq $34,793 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 91/87=1.05 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.14 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -3.648%, 30m change -3.648%, first touch neither, hypothetical exit F6_TIME -5.556% → LOSS
