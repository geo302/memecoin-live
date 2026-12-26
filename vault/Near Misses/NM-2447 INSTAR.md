---
near_miss: "NM-2447"
symbol: "INSTAR"
contract: "0xc32F9d477C5452Eb600911B8c906d9e6868082A5"
detected_at: "2026-12-19T19:34:28-05:00"
failed_check: "F4"
failed_detail: "buys/sells 117/84=1.39 (need >=2)"
margin_diff: -0.607
margin_diff_pct: -30.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 23.664
max_drawdown_pct: 0.0
chg_30m_pct: 22.762
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.215
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2447 INSTAR

Coin: [[INSTAR-c32f82a5]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 117/84=1.39 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +244% (need +50..+300), 1h +776% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.83 (need >=0.82)
- [[Rule F3]] PASS: liq $30,021 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 117/84=1.39 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.61 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 23.664%, max drawdown 0.0%, 30m change 22.762%, first touch TP, hypothetical exit TP 21.215% → WIN
