---
near_miss: "NM-4899"
symbol: "JAMES"
contract: "0x982066c95cf69b2A71E46031e80d1E91F1ADb50E"
detected_at: "2026-12-25T22:57:02-05:00"
failed_check: "F4"
failed_detail: "buys/sells 82/59=1.39 (need >=2)"
margin_diff: -0.61
margin_diff_pct: -30.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 5.606
max_drawdown_pct: -0.3
chg_30m_pct: 5.606
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 3.514
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4899 JAMES

Coin: [[JAMES-9820b50e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 82/59=1.39 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +239% (need +50..+300), 1h +239% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.05 (need >=0.82)
- [[Rule F3]] PASS: liq $43,293 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 82/59=1.39 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.83 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 5.606%, max drawdown -0.3%, 30m change 5.606%, first touch neither, hypothetical exit F6_TIME 3.514% → WIN
