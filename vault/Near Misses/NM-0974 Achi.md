---
near_miss: "NM-0974"
symbol: "Achi"
contract: "0xBBF7ed8F0AF90C83E0770dF208A816729EEC81Bf"
detected_at: "2026-12-16T01:43:23-05:00"
failed_check: "F4"
failed_detail: "buys/sells 96/79=1.22 (need >=2)"
margin_diff: -0.785
margin_diff_pct: -39.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -15.789
chg_30m_pct: -15.789
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -14.706
hypothetical_outcome: "LOSS"
smart_wallet_count: 25
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0974 Achi

Coin: [[Achi-bbf781bf]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 96/79=1.22 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +227% (need +50..+300), 1h +227% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $37,870 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 96/79=1.22 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.37 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -15.789%, 30m change -15.789%, first touch SL, hypothetical exit STOP -14.706% → LOSS
