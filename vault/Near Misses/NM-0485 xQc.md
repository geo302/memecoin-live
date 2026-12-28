---
near_miss: "NM-0485"
symbol: "xQc"
contract: "0xFce5129cdB5514A4fb08e0655fb6400026d09ca5"
detected_at: "2026-12-12T13:56:26-05:00"
failed_check: "F1"
failed_detail: "5m +397% (need +50..+300), 1h +397% (need <= +3500)"
margin_diff: 97.0
margin_diff_pct: 32.33
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 23.333
max_drawdown_pct: 0.0
chg_30m_pct: 23.333
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.891
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0485 xQc

Coin: [[xQc-fce59ca5]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +397% (need +50..+300), 1h +397% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +397% (need +50..+300), 1h +397% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $21,146 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 49/24=2.04 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.91 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 23.333%, max drawdown 0.0%, 30m change 23.333%, first touch TP, hypothetical exit TP 20.891% → WIN
