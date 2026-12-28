---
near_miss: "NM-4785"
symbol: "TAPP"
contract: "0x2acd87b844386f2b401956d34827D459c9B934Ff"
detected_at: "2026-12-25T17:06:01-05:00"
failed_check: "F4"
failed_detail: "buys/sells 78/60=1.30 (need >=2)"
margin_diff: -0.7
margin_diff_pct: -35.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 19.692
max_drawdown_pct: 0.0
chg_30m_pct: 19.692
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 17.322
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4785 TAPP

Coin: [[TAPP-2acd34ff]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 78/60=1.30 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +259% (need +50..+300), 1h +259% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.90 (need >=0.82)
- [[Rule F3]] PASS: liq $45,350 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 78/60=1.30 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.5 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 19.692%, max drawdown 0.0%, 30m change 19.692%, first touch neither, hypothetical exit TIME_30M 17.322% → WIN
