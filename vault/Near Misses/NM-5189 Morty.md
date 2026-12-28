---
near_miss: "NM-5189"
symbol: "Morty"
contract: "0x3B96eE5EeAfA0d03941FBf85b7c899B5B8d71406"
detected_at: "2026-12-26T15:03:16-05:00"
failed_check: "F1"
failed_detail: "5m +310% (need +50..+300), 1h +310% (need <= +3500)"
margin_diff: 10.0
margin_diff_pct: 3.33
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 39.553
max_drawdown_pct: -11.967
chg_30m_pct: 39.553
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -13.71
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-5189 Morty

Coin: [[Morty-3b961406]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +310% (need +50..+300), 1h +310% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +310% (need +50..+300), 1h +310% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.37 (need >=0.82)
- [[Rule F3]] PASS: liq $20,807 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 93/44=2.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.6 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 39.553%, max drawdown -11.967%, 30m change 39.553%, first touch SL, hypothetical exit STOP -13.71% → LOSS
