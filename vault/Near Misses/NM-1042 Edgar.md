---
near_miss: "NM-1042"
symbol: "Edgar"
contract: "0xD4d355Af21F47878a4E39Df486930018cCD492a1"
detected_at: "2026-12-16T06:36:37-05:00"
failed_check: "F4"
failed_detail: "buys/sells 82/65=1.26 (need >=2)"
margin_diff: -0.738
margin_diff_pct: -36.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 8.77
max_drawdown_pct: 0.0
chg_30m_pct: 5.804
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 3.709
hypothetical_outcome: "WIN"
smart_wallet_count: 25
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1042 Edgar

Coin: [[Edgar-d4d392a1]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 82/65=1.26 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +206% (need +50..+300), 1h +206% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $36,257 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 82/65=1.26 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.36 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 8.77%, max drawdown 0.0%, 30m change 5.804%, first touch neither, hypothetical exit F6_TIME 3.709% → WIN
