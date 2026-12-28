---
near_miss: "NM-0460"
symbol: "Moe"
contract: "0x30D8573Cb400Dc4460D2D60eA12F9ABe4e47d735"
detected_at: "2026-12-12T09:31:07-05:00"
failed_check: "F1"
failed_detail: "5m +447% (need +50..+300), 1h +447% (need <= +3500)"
margin_diff: 147.0
margin_diff_pct: 49.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 12.403
max_drawdown_pct: -0.918
chg_30m_pct: 0.2
tp_before_sl: false
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -2.88
hypothetical_outcome: "LOSS"
smart_wallet_count: 25
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0460 Moe

Coin: [[Moe-30d8d735]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +447% (need +50..+300), 1h +447% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +447% (need +50..+300), 1h +447% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $22,390 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 55/26=2.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.14 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 12.403%, max drawdown -0.918%, 30m change 0.2%, first touch neither, hypothetical exit BREAKEVEN -2.88% → LOSS
