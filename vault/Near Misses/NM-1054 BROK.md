---
near_miss: "NM-1054"
symbol: "BROK"
contract: "0x4f1b188a2be9EDe3364939f937e46f987c05fa8F"
detected_at: "2026-12-16T08:10:01-05:00"
failed_check: "F4"
failed_detail: "buys/sells 76/62=1.23 (need >=2)"
margin_diff: -0.774
margin_diff_pct: -38.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 39.366
max_drawdown_pct: 0.0
chg_30m_pct: 39.366
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 31.429
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1054 BROK

Coin: [[BROK-4f1bfa8f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 76/62=1.23 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +175% (need +50..+300), 1h +175% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.99 (need >=0.82)
- [[Rule F3]] PASS: liq $34,279 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 76/62=1.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.44 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 39.366%, max drawdown 0.0%, 30m change 39.366%, first touch TP, hypothetical exit TP 31.429% → WIN
