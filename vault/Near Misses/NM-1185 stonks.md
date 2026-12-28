---
near_miss: "NM-1185"
symbol: "stonks"
contract: "0x837D6c11c8a38f0f5419d49fC22E1DC6Bf3522c5"
detected_at: "2026-12-16T18:43:44-05:00"
failed_check: "F4"
failed_detail: "buys/sells 67/56=1.20 (need >=2)"
margin_diff: -0.804
margin_diff_pct: -40.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 54.622
max_drawdown_pct: 0.0
chg_30m_pct: 54.622
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 51.56
hypothetical_outcome: "WIN"
smart_wallet_count: 32
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1185 stonks

Coin: [[stonks-837d22c5]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 67/56=1.20 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +134% (need +50..+300), 1h +134% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $31,153 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 67/56=1.20 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.25 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 54.622%, max drawdown 0.0%, 30m change 54.622%, first touch TP, hypothetical exit TP 51.56% → WIN
