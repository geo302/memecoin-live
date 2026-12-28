---
near_miss: "NM-4260"
symbol: "Honke"
contract: "0x786535e12D600EDA063F928e90795106f4203d72"
detected_at: "2026-12-24T08:34:55-05:00"
failed_check: "F4"
failed_detail: "buys/sells 55/44=1.25 (need >=2)"
margin_diff: -0.75
margin_diff_pct: -37.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 69.237
max_drawdown_pct: 0.0
chg_30m_pct: 69.237
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 55.607
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4260 Honke

Coin: [[Honke-78653d72]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 55/44=1.25 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +120% (need +50..+300), 1h +120% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.96 (need >=0.82)
- [[Rule F3]] PASS: liq $35,011 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 55/44=1.25 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.46 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 69.237%, max drawdown 0.0%, 30m change 69.237%, first touch TP, hypothetical exit TP 55.607% → WIN
