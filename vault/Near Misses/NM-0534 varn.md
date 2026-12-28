---
near_miss: "NM-0534"
symbol: "varn"
contract: "0xD4CB35ea265F89a3274aC1A09b0d8fA4807495FC"
detected_at: "2026-12-12T20:53:02-05:00"
failed_check: "F1"
failed_detail: "5m +528% (need +50..+300), 1h +528% (need <= +3500)"
margin_diff: 228.0
margin_diff_pct: 76.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 2.553
max_drawdown_pct: -7.876
chg_30m_pct: -1.38
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -3.332
hypothetical_outcome: "LOSS"
smart_wallet_count: 1
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0534 varn

Coin: [[varn-d4cb95fc]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +528% (need +50..+300), 1h +528% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +528% (need +50..+300), 1h +528% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $23,873 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 60/30=2.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.87 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 2.553%, max drawdown -7.876%, 30m change -1.38%, first touch neither, hypothetical exit F6_TIME -3.332% → LOSS
