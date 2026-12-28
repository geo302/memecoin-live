---
near_miss: "NM-0557"
symbol: "ZKCOIN"
contract: "0x5A090ae3Aa335531D083418B6505c552f8543aB6"
detected_at: "2026-12-13T00:21:47-05:00"
failed_check: "F1"
failed_detail: "5m +533% (need +50..+300), 1h +533% (need <= +3500)"
margin_diff: 233.0
margin_diff_pct: 77.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -8.731
chg_30m_pct: -8.731
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -10.538
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0557 ZKCOIN

Coin: [[ZKCOIN-5a093ab6]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +533% (need +50..+300), 1h +533% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +533% (need +50..+300), 1h +533% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] PASS: liq $24,307 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 64/32=2.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.93 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -8.731%, 30m change -8.731%, first touch neither, hypothetical exit F6_TIME -10.538% → LOSS
