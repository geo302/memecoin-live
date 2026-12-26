---
near_miss: "NM-2315"
symbol: "Nova"
contract: "0xBfd1d240071039E5a4Ac4e11d1da1B69cbb8935D"
detected_at: "2026-12-19T12:33:35-05:00"
failed_check: "F4"
failed_detail: "buys/sells 60/50=1.20 (need >=2)"
margin_diff: -0.8
margin_diff_pct: -40.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 70.203
max_drawdown_pct: 0.0
chg_30m_pct: 70.203
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 53.041
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2315 Nova

Coin: [[Nova-bfd1935d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 60/50=1.20 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +130% (need +50..+300), 1h +130% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $35,039 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 60/50=1.20 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.26 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 70.203%, max drawdown 0.0%, 30m change 70.203%, first touch TP, hypothetical exit TP 53.041% → WIN
