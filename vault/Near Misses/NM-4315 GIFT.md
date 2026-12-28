---
near_miss: "NM-4315"
symbol: "GIFT"
contract: "0xda8801EBE9e6b52d02DA083B0e644b6e7f2aA984"
detected_at: "2026-12-24T12:05:41-05:00"
failed_check: "F4"
failed_detail: "buys/sells 73/69=1.06 (need >=2)"
margin_diff: -0.942
margin_diff_pct: -47.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 14.514
max_drawdown_pct: 0.0
chg_30m_pct: 14.514
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 12.247
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4315 GIFT

Coin: [[GIFT-da88a984]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 73/69=1.06 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +216% (need +50..+300), 1h +216% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.96 (need >=0.82)
- [[Rule F3]] PASS: liq $42,180 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 73/69=1.06 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.08 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 14.514%, max drawdown 0.0%, 30m change 14.514%, first touch neither, hypothetical exit TIME_30M 12.247% → WIN
