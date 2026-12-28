---
near_miss: "NM-3015"
symbol: "ROBOTIC"
contract: "0x41F1c408FA8ef7559aD535Ac27cf639e25b79C46"
detected_at: "2026-12-21T02:39:53-05:00"
failed_check: "F4"
failed_detail: "buys/sells 93/75=1.24 (need >=2)"
margin_diff: -0.76
margin_diff_pct: -38.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 29.987
max_drawdown_pct: 0.0
chg_30m_pct: 29.987
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 27.413
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3015 ROBOTIC

Coin: [[ROBOTIC-41f19c46]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 93/75=1.24 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +167% (need +50..+300), 1h +167% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.20 (need >=0.82)
- [[Rule F3]] PASS: liq $37,384 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 93/75=1.24 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.68 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 29.987%, max drawdown 0.0%, 30m change 29.987%, first touch TP, hypothetical exit TP 27.413% → WIN
