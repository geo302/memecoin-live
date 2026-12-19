---
near_miss: "NM-1300"
symbol: "TOYS"
contract: "0x6fCc124F6d1616B645B382074E89B9813C00588D"
detected_at: "2026-12-17T03:31:24-05:00"
failed_check: "F4"
failed_detail: "buys/sells 85/77=1.10 (need >=2)"
margin_diff: -0.896
margin_diff_pct: -44.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -12.68
chg_30m_pct: -12.68
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -13.844
hypothetical_outcome: "LOSS"
smart_wallet_count: 30
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1300 TOYS

Coin: [[TOYS-6fcc588d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 85/77=1.10 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +229% (need +50..+300), 1h +229% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.00 (need >=0.82)
- [[Rule F3]] PASS: liq $38,350 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 85/77=1.10 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.2 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -12.68%, 30m change -12.68%, first touch SL, hypothetical exit STOP -13.844% → LOSS
