---
near_miss: "NM-2514"
symbol: "INSTAR"
contract: "0x677F001b835AC2770f5d84F9fc1b674b85f68889"
detected_at: "2026-12-19T23:00:42-05:00"
failed_check: "F4"
failed_detail: "buys/sells 77/63=1.22 (need >=2)"
margin_diff: -0.778
margin_diff_pct: -38.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 27.732
max_drawdown_pct: 0.0
chg_30m_pct: 27.732
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.806
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2514 INSTAR

Coin: [[INSTAR-677f8889]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 77/63=1.22 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +172% (need +50..+300), 1h +172% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.90 (need >=0.82)
- [[Rule F3]] PASS: liq $38,382 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 77/63=1.22 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.34 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 27.732%, max drawdown 0.0%, 30m change 27.732%, first touch TP, hypothetical exit TP 20.806% → WIN
