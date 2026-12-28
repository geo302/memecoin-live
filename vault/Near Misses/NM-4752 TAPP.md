---
near_miss: "NM-4752"
symbol: "TAPP"
contract: "0x9feE85b364F10511e7a327027CC6E99bD3004827"
detected_at: "2026-12-25T14:59:47-05:00"
failed_check: "F4"
failed_detail: "buys/sells 74/57=1.30 (need >=2)"
margin_diff: -0.702
margin_diff_pct: -35.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 9.967
max_drawdown_pct: 0.0
chg_30m_pct: 1.211
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -0.793
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4752 TAPP

Coin: [[TAPP-9fee4827]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 74/57=1.30 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +207% (need +50..+300), 1h +207% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $41,516 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 74/57=1.30 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.48 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 9.967%, max drawdown 0.0%, 30m change 1.211%, first touch neither, hypothetical exit F6_TIME -0.793% → LOSS
