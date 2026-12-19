---
near_miss: "NM-0729"
symbol: "Billy"
contract: "0xeCD6098403532703ae40E61997ee6B53663f6FF9"
detected_at: "2026-12-15T05:44:38-05:00"
failed_check: "F4"
failed_detail: "buys/sells 103/85=1.21 (need >=2)"
margin_diff: -0.788
margin_diff_pct: -39.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 6.915
max_drawdown_pct: 0.0
chg_30m_pct: 6.915
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 4.798
hypothetical_outcome: "WIN"
smart_wallet_count: 36
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0729 Billy

Coin: [[Billy-ecd66ff9]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 103/85=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +189% (need +50..+300), 1h +189% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.07 (need >=0.82)
- [[Rule F3]] PASS: liq $35,421 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 103/85=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.49 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 6.915%, max drawdown 0.0%, 30m change 6.915%, first touch neither, hypothetical exit F6_TIME 4.798% → WIN
