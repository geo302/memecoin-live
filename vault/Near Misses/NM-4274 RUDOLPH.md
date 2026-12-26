---
near_miss: "NM-4274"
symbol: "RUDOLPH"
contract: "0x4C35d5C2E3AE7C4e38d4c4273D37E19Dc30fF8d1"
detected_at: "2026-12-24T09:19:09-05:00"
failed_check: "F4"
failed_detail: "buys/sells 61/45=1.36 (need >=2)"
margin_diff: -0.644
margin_diff_pct: -32.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 39.858
max_drawdown_pct: 0.0
chg_30m_pct: 39.858
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 27.12
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4274 RUDOLPH

Coin: [[RUDOLPH-4c35f8d1]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 61/45=1.36 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +209% (need +50..+300), 1h +209% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $41,567 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 61/45=1.36 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.59 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 39.858%, max drawdown 0.0%, 30m change 39.858%, first touch TP, hypothetical exit TP 27.12% → WIN
