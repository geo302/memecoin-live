---
near_miss: "NM-0944"
symbol: "Popcat"
contract: "0xd8Ef448C933DC9D4513b477eF64D93eb7c49F1Af"
detected_at: "2026-12-15T23:24:29-05:00"
failed_check: "F4"
failed_detail: "buys/sells 91/87=1.05 (need >=2)"
margin_diff: -0.954
margin_diff_pct: -47.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 20.64
max_drawdown_pct: 0.0
chg_30m_pct: 20.64
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 18.251
hypothetical_outcome: "WIN"
smart_wallet_count: 28
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0944 Popcat

Coin: [[Popcat-d8eff1af]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 91/87=1.05 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +124% (need +50..+300), 1h +124% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.21 (need >=0.82)
- [[Rule F3]] PASS: liq $31,776 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 91/87=1.05 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.31 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 20.64%, max drawdown 0.0%, 30m change 20.64%, first touch neither, hypothetical exit TIME_30M 18.251% → WIN
