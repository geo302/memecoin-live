---
near_miss: "NM-4997"
symbol: "Freenet"
contract: "0x3c0b3a344dBD43f8CC3f2Cb5b9F5c4D5eD45ddc2"
detected_at: "2026-12-26T04:19:34-05:00"
failed_check: "F4"
failed_detail: "buys/sells 65/46=1.41 (need >=2)"
margin_diff: -0.587
margin_diff_pct: -29.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 48.972
max_drawdown_pct: 0.0
chg_30m_pct: 48.972
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 36.447
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4997 Freenet

Coin: [[Freenet-3c0bddc2]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 65/46=1.41 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +164% (need +50..+300), 1h +164% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.82 (need >=0.82)
- [[Rule F3]] PASS: liq $38,332 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 65/46=1.41 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.65 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 48.972%, max drawdown 0.0%, 30m change 48.972%, first touch TP, hypothetical exit TP 36.447% → WIN
