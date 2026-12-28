---
near_miss: "NM-4334"
symbol: "Ultron"
contract: "0x81955576de8e33091c73b46868a37f15191bD792"
detected_at: "2026-12-24T13:19:35-05:00"
failed_check: "F4"
failed_detail: "buys/sells 62/50=1.24 (need >=2)"
margin_diff: -0.76
margin_diff_pct: -38.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 44.969
max_drawdown_pct: 0.0
chg_30m_pct: 40.041
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 42.099
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4334 Ultron

Coin: [[Ultron-8195d792]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 62/50=1.24 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +149% (need +50..+300), 1h +149% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $37,039 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 62/50=1.24 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.34 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 44.969%, max drawdown 0.0%, 30m change 40.041%, first touch TP, hypothetical exit TP 42.099% → WIN
