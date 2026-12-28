---
near_miss: "NM-1260"
symbol: "NEMOCHONK"
contract: "0x50D5d08C8a375239383AAED41EF522d7EEcfc837"
detected_at: "2026-12-17T00:30:36-05:00"
failed_check: "F4"
failed_detail: "buys/sells 78/70=1.11 (need >=2)"
margin_diff: -0.886
margin_diff_pct: -44.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 8.621
max_drawdown_pct: -1.663
chg_30m_pct: -1.663
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -3.61
hypothetical_outcome: "LOSS"
smart_wallet_count: 15
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1260 NEMOCHONK

Coin: [[NEMOCHONK-50d5c837]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 78/70=1.11 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +209% (need +50..+300), 1h +209% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $37,011 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 78/70=1.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.1 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 8.621%, max drawdown -1.663%, 30m change -1.663%, first touch neither, hypothetical exit F6_TIME -3.61% → LOSS
