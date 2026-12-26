---
near_miss: "NM-2622"
symbol: "INSTAR"
contract: "0xb1bbd1f4fEE0EA4665ED45984c9D7dBbFC022E17"
detected_at: "2026-12-20T04:40:15-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/69=1.17 (need >=2)"
margin_diff: -0.826
margin_diff_pct: -41.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 28.725
max_drawdown_pct: 0.0
chg_30m_pct: 28.725
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 26.176
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2622 INSTAR

Coin: [[INSTAR-b1bb2e17]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/69=1.17 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +188% (need +50..+300), 1h +188% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $39,602 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/69=1.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.22 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 28.725%, max drawdown 0.0%, 30m change 28.725%, first touch TP, hypothetical exit TP 26.176% → WIN
