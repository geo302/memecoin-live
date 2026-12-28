---
near_miss: "NM-2309"
symbol: "VYCKA"
contract: "0x82a9f0fda1028a6806df4fcc1385296e3672e663"
detected_at: "2026-12-19T12:16:47-05:00"
failed_check: "F4"
failed_detail: "buys/sells 67/54=1.24 (need >=2)"
margin_diff: -0.759
margin_diff_pct: -37.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 22.019
max_drawdown_pct: 0.0
chg_30m_pct: 22.019
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.603
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2309 VYCKA

Coin: [[VYCKA-82a9e663]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 67/54=1.24 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +156.88% (need +50..+300), 1h +156.88% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $35,421 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 67/54=1.24 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.37 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 22.019%, max drawdown 0.0%, 30m change 22.019%, first touch TP, hypothetical exit TP 19.603% → WIN
