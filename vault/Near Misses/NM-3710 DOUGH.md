---
near_miss: "NM-3710"
symbol: "DOUGH"
contract: "0x3E6cBe53Ab0a5FF50Dd6A8229f48e3C50E47E8DC"
detected_at: "2026-12-22T23:29:58-05:00"
failed_check: "F4"
failed_detail: "buys/sells 64/48=1.33 (need >=2)"
margin_diff: -0.667
margin_diff_pct: -33.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 21.212
max_drawdown_pct: 0.0
chg_30m_pct: 10.853
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 18.812
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3710 DOUGH

Coin: [[DOUGH-3e6ce8dc]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 64/48=1.33 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +148% (need +50..+300), 1h +148% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $36,049 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 64/48=1.33 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.54 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 21.212%, max drawdown 0.0%, 30m change 10.853%, first touch TP, hypothetical exit TP 18.812% → WIN
