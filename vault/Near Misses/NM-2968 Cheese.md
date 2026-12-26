---
near_miss: "NM-2968"
symbol: "Cheese"
contract: "0xfb9d032052ADe46854Ae0B9A8F7A1925BC4667b2"
detected_at: "2026-12-20T23:10:14-05:00"
failed_check: "F4"
failed_detail: "buys/sells 88/73=1.21 (need >=2)"
margin_diff: -0.795
margin_diff_pct: -39.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 38.193
max_drawdown_pct: 0.0
chg_30m_pct: 38.193
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 35.457
hypothetical_outcome: "WIN"
smart_wallet_count: 22
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2968 Cheese

Coin: [[Cheese-fb9d67b2]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 88/73=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +184% (need +50..+300), 1h +184% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.09 (need >=0.82)
- [[Rule F3]] PASS: liq $38,119 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 88/73=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.5 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 38.193%, max drawdown 0.0%, 30m change 38.193%, first touch TP, hypothetical exit TP 35.457% → WIN
