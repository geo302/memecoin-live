---
near_miss: "NM-5044"
symbol: "Freenet"
contract: "0x7C21e914fc7ee3Dc1C603394358d4791E8861B2c"
detected_at: "2026-12-26T06:53:12-05:00"
failed_check: "F4"
failed_detail: "buys/sells 70/47=1.49 (need >=2)"
margin_diff: -0.511
margin_diff_pct: -25.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 12.233
max_drawdown_pct: -12.055
chg_30m_pct: 12.233
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -13.796
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-5044 Freenet

Coin: [[Freenet-7c211b2c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 70/47=1.49 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +185% (need +50..+300), 1h +185% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $39,924 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 70/47=1.49 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.83 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 12.233%, max drawdown -12.055%, 30m change 12.233%, first touch SL, hypothetical exit STOP -13.796% → LOSS
