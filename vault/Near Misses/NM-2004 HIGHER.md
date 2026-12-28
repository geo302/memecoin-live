---
near_miss: "NM-2004"
symbol: "HIGHER"
contract: "0x6719E8Ba49765f867fBc89E2819B66e42566ab01"
detected_at: "2026-12-18T22:04:05-05:00"
failed_check: "F4"
failed_detail: "buys/sells 80/65=1.23 (need >=2)"
margin_diff: -0.769
margin_diff_pct: -38.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.89
max_drawdown_pct: 0.0
chg_30m_pct: 0.89
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.108
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2004 HIGHER

Coin: [[HIGHER-6719ab01]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 80/65=1.23 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +226% (need +50..+300), 1h +226% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $42,269 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 80/65=1.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.41 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.89%, max drawdown 0.0%, 30m change 0.89%, first touch neither, hypothetical exit F6_TIME -1.108% → LOSS
