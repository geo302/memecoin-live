---
near_miss: "NM-0585"
symbol: "Yonezu"
contract: "0x798D0A2B0439F1531925EEb6d06D87aDAd9983d2"
detected_at: "2026-12-13T05:07:21-05:00"
failed_check: "F1"
failed_detail: "5m +490% (need +50..+300), 1h +490% (need <= +3500)"
margin_diff: 190.0
margin_diff_pct: 63.33
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -16.894
chg_30m_pct: -16.894
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -18.54
hypothetical_outcome: "LOSS"
smart_wallet_count: 26
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0585 Yonezu

Coin: [[Yonezu-798d83d2]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +490% (need +50..+300), 1h +490% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +490% (need +50..+300), 1h +490% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $23,429 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 52/25=2.08 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.11 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -16.894%, 30m change -16.894%, first touch SL, hypothetical exit STOP -18.54% → LOSS
