---
near_miss: "NM-4149"
symbol: "curveball"
contract: "0xE59EcDdAC6a053f2f526F6eCe636273d08B0930C"
detected_at: "2026-12-24T02:53:10-05:00"
failed_check: "F4"
failed_detail: "buys/sells 53/46=1.15 (need >=2)"
margin_diff: -0.848
margin_diff_pct: -42.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 37.732
max_drawdown_pct: 0.0
chg_30m_pct: 20.412
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 35.005
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4149 curveball

Coin: [[curveball-e59e930c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 53/46=1.15 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +133% (need +50..+300), 1h +133% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $36,845 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 53/46=1.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.16 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 37.732%, max drawdown 0.0%, 30m change 20.412%, first touch TP, hypothetical exit TP 35.005% → WIN
