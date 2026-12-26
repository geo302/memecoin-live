---
near_miss: "NM-2511"
symbol: "INSTAR"
contract: "0xeB07CCd1F2451d69489519896fCF9e23F444FDd4"
detected_at: "2026-12-19T22:47:34-05:00"
failed_check: "F4"
failed_detail: "buys/sells 98/76=1.29 (need >=2)"
margin_diff: -0.711
margin_diff_pct: -35.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 5.35
max_drawdown_pct: 0.0
chg_30m_pct: 5.35
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 3.264
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2511 INSTAR

Coin: [[INSTAR-eb07fdd4]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 98/76=1.29 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +222% (need +50..+300), 1h +222% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.10 (need >=0.82)
- [[Rule F3]] PASS: liq $41,670 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 98/76=1.29 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.68 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 5.35%, max drawdown 0.0%, 30m change 5.35%, first touch neither, hypothetical exit F6_TIME 3.264% → WIN
