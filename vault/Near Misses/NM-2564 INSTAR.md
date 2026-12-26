---
near_miss: "NM-2564"
symbol: "INSTAR"
contract: "0x87f371DB2Be0293EB3c57Ac6643a90f724c7db96"
detected_at: "2026-12-20T01:54:35-05:00"
failed_check: "F4"
failed_detail: "buys/sells 74/60=1.23 (need >=2)"
margin_diff: -0.767
margin_diff_pct: -38.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 23.397
max_drawdown_pct: 0.0
chg_30m_pct: 23.397
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 18.858
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2564 INSTAR

Coin: [[INSTAR-87f3db96]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 74/60=1.23 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +190% (need +50..+300), 1h +190% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $39,605 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 74/60=1.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.31 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 23.397%, max drawdown 0.0%, 30m change 23.397%, first touch TP, hypothetical exit TP 18.858% → WIN
