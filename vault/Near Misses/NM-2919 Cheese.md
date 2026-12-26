---
near_miss: "NM-2919"
symbol: "Cheese"
contract: "0xE79b7912821c46CFe46db9847E5f264Bf459827D"
detected_at: "2026-12-20T19:50:26-05:00"
failed_check: "F4"
failed_detail: "buys/sells 90/69=1.30 (need >=2)"
margin_diff: -0.696
margin_diff_pct: -34.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 30.023
max_drawdown_pct: 0.0
chg_30m_pct: 30.023
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.952
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2919 Cheese

Coin: [[Cheese-e79b827d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 90/69=1.30 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +198% (need +50..+300), 1h +198% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.18 (need >=0.82)
- [[Rule F3]] PASS: liq $39,663 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 90/69=1.30 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.79 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 30.023%, max drawdown 0.0%, 30m change 30.023%, first touch TP, hypothetical exit TP 21.952% → WIN
