---
near_miss: "NM-1249"
symbol: "POICHONK"
contract: "0x5e2b72e1f0EDF2d6Db0E6a508D4da6B399a2394b"
detected_at: "2026-12-16T23:41:01-05:00"
failed_check: "F4"
failed_detail: "buys/sells 91/87=1.05 (need >=2)"
margin_diff: -0.954
margin_diff_pct: -47.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 29.545
max_drawdown_pct: 0.0
chg_30m_pct: 29.545
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 26.98
hypothetical_outcome: "WIN"
smart_wallet_count: 43
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1249 POICHONK

Coin: [[POICHONK-5e2b394b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 91/87=1.05 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +185% (need +50..+300), 1h +185% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.06 (need >=0.82)
- [[Rule F3]] PASS: liq $35,475 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 91/87=1.05 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.15 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 29.545%, max drawdown 0.0%, 30m change 29.545%, first touch TP, hypothetical exit TP 26.98% → WIN
