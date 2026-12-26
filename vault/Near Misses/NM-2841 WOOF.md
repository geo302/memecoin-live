---
near_miss: "NM-2841"
symbol: "WOOF"
contract: "0x65bd9c4f8F480A4ae6bb7c920695bfB4d193d2eB"
detected_at: "2026-12-20T15:20:35-05:00"
failed_check: "F4"
failed_detail: "buys/sells 96/84=1.14 (need >=2)"
margin_diff: -0.857
margin_diff_pct: -42.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 24.972
max_drawdown_pct: -2.768
chg_30m_pct: 24.972
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.497
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2841 WOOF

Coin: [[WOOF-65bdd2eb]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 96/84=1.14 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +203% (need +50..+300), 1h +203% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.11 (need >=0.82)
- [[Rule F3]] PASS: liq $40,695 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 96/84=1.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.39 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 24.972%, max drawdown -2.768%, 30m change 24.972%, first touch TP, hypothetical exit TP 22.497% → WIN
