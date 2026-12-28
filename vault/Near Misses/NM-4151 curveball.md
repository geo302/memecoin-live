---
near_miss: "NM-4151"
symbol: "curveball"
contract: "0x19ACd2a2BFed5E63bFDA6b57015B4b8c29fa8564"
detected_at: "2026-12-24T02:59:32-05:00"
failed_check: "F4"
failed_detail: "buys/sells 61/48=1.27 (need >=2)"
margin_diff: -0.729
margin_diff_pct: -36.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 31.625
max_drawdown_pct: 0.0
chg_30m_pct: 22.37
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 29.018
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4151 curveball

Coin: [[curveball-19ac8564]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 61/48=1.27 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +158% (need +50..+300), 1h +158% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $37,454 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 61/48=1.27 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.37 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 31.625%, max drawdown 0.0%, 30m change 22.37%, first touch TP, hypothetical exit TP 29.018% → WIN
