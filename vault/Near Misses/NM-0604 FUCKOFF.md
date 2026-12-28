---
near_miss: "NM-0604"
symbol: "FUCKOFF"
contract: "0xFB478d1d73A7811F68498552f77551DC945C8e4b"
detected_at: "2026-12-13T08:07:00-05:00"
failed_check: "F1"
failed_detail: "5m +374% (need +50..+300), 1h +374% (need <= +3500)"
margin_diff: 74.0
margin_diff_pct: 24.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 21.807
max_drawdown_pct: 0.0
chg_30m_pct: 21.807
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.395
hypothetical_outcome: "WIN"
smart_wallet_count: 23
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0604 FUCKOFF

Coin: [[FUCKOFF-fb478e4b]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +374% (need +50..+300), 1h +374% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +374% (need +50..+300), 1h +374% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $20,835 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 51/25=2.04 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.96 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 21.807%, max drawdown 0.0%, 30m change 21.807%, first touch TP, hypothetical exit TP 19.395% → WIN
