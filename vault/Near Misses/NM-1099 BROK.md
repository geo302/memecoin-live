---
near_miss: "NM-1099"
symbol: "BROK"
contract: "0x7Acadb98613B22799683AbfedFfE419B64479b29"
detected_at: "2026-12-16T12:20:10-05:00"
failed_check: "F4"
failed_detail: "buys/sells 79/63=1.25 (need >=2)"
margin_diff: -0.746
margin_diff_pct: -37.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1.599
max_drawdown_pct: 0.0
chg_30m_pct: 1.599
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -0.413
hypothetical_outcome: "LOSS"
smart_wallet_count: 20
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1099 BROK

Coin: [[BROK-7aca9b29]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 79/63=1.25 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +178% (need +50..+300), 1h +178% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $32,992 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 79/63=1.25 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.42 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 1.599%, max drawdown 0.0%, 30m change 1.599%, first touch neither, hypothetical exit F6_TIME -0.413% → LOSS
