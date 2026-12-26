---
near_miss: "NM-0761"
symbol: "KESTREL"
contract: "0x01239DE6292f3259C375f609f2101cE27EF8eA61"
detected_at: "2026-12-15T08:30:36-05:00"
failed_check: "F4"
failed_detail: "buys/sells 83/70=1.19 (need >=2)"
margin_diff: -0.814
margin_diff_pct: -40.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 10.055
max_drawdown_pct: 0.0
chg_30m_pct: 5.647
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 3.555
hypothetical_outcome: "WIN"
smart_wallet_count: 23
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0761 KESTREL

Coin: [[KESTREL-0123ea61]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 83/70=1.19 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +175% (need +50..+300), 1h +175% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $35,000 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 83/70=1.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.25 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 10.055%, max drawdown 0.0%, 30m change 5.647%, first touch neither, hypothetical exit F6_TIME 3.555% → WIN
