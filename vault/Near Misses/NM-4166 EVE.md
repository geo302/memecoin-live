---
near_miss: "NM-4166"
symbol: "EVE"
contract: "0x6E9f5AEAD0bd43d40B2f8A47004189071D23b84c"
detected_at: "2026-12-24T03:40:02-05:00"
failed_check: "F4"
failed_detail: "buys/sells 76/60=1.27 (need >=2)"
margin_diff: -0.733
margin_diff_pct: -36.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 39.854
max_drawdown_pct: -2.673
chg_30m_pct: 39.854
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 37.085
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4166 EVE

Coin: [[EVE-6e9fb84c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 76/60=1.27 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +179% (need +50..+300), 1h +179% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.07 (need >=0.82)
- [[Rule F3]] PASS: liq $39,419 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 76/60=1.27 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.6 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 39.854%, max drawdown -2.673%, 30m change 39.854%, first touch TP, hypothetical exit TP 37.085% → WIN
