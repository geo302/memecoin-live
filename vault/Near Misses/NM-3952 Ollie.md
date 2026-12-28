---
near_miss: "NM-3952"
symbol: "Ollie"
contract: "0x4742F3Da23F4263f09B83Beb8C41b9e0415f3Dc7"
detected_at: "2026-12-23T15:09:57-05:00"
failed_check: "F4"
failed_detail: "buys/sells 87/66=1.32 (need >=2)"
margin_diff: -0.682
margin_diff_pct: -34.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 10.059
max_drawdown_pct: 0.0
chg_30m_pct: 10.059
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 7.879
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3952 Ollie

Coin: [[Ollie-47423dc7]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 87/66=1.32 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +230% (need +50..+300), 1h +230% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.06 (need >=0.82)
- [[Rule F3]] PASS: liq $41,412 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 87/66=1.32 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.7 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 10.059%, max drawdown 0.0%, 30m change 10.059%, first touch neither, hypothetical exit F6_TIME 7.879% → WIN
