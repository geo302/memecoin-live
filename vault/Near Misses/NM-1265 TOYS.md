---
near_miss: "NM-1265"
symbol: "TOYS"
contract: "0x549781AA4923175787b5C3f83dE739C29E1b2B3a"
detected_at: "2026-12-17T00:55:48-05:00"
failed_check: "F4"
failed_detail: "buys/sells 82/72=1.14 (need >=2)"
margin_diff: -0.861
margin_diff_pct: -43.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 27.538
max_drawdown_pct: 0.0
chg_30m_pct: 27.538
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 25.013
hypothetical_outcome: "WIN"
smart_wallet_count: 23
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1265 TOYS

Coin: [[TOYS-54972b3a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 82/72=1.14 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +186% (need +50..+300), 1h +186% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.00 (need >=0.82)
- [[Rule F3]] PASS: liq $35,659 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 82/72=1.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.28 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 27.538%, max drawdown 0.0%, 30m change 27.538%, first touch TP, hypothetical exit TP 25.013% → WIN
