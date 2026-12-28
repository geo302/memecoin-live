---
near_miss: "NM-1335"
symbol: "Binu"
contract: "0xc63cF14557c042Bb8d32CE16f031D3b0F3B7f250"
detected_at: "2026-12-17T05:36:28-05:00"
failed_check: "F4"
failed_detail: "buys/sells 67/55=1.22 (need >=2)"
margin_diff: -0.782
margin_diff_pct: -39.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 6.417
max_drawdown_pct: 0.0
chg_30m_pct: 6.276
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 4.172
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1335 Binu

Coin: [[Binu-c63cf250]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 67/55=1.22 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +165% (need +50..+300), 1h +165% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.82 (need >=0.82)
- [[Rule F3]] PASS: liq $34,900 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 67/55=1.22 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.26 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 6.417%, max drawdown 0.0%, 30m change 6.276%, first touch neither, hypothetical exit F6_TIME 4.172% → WIN
