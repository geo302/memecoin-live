---
near_miss: "NM-0437"
symbol: "CALYPSO"
contract: "0x66b97A030FAc219234216739eDb85eA67ADB287a"
detected_at: "2026-12-11T19:34:20-05:00"
failed_check: "F4"
failed_detail: "buys/sells 159/103=1.54 (need >=2)"
margin_diff: -0.456
margin_diff_pct: -22.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 36.943
max_drawdown_pct: -32.564
chg_30m_pct: -14.431
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -16.867
hypothetical_outcome: "LOSS"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0437 CALYPSO

Coin: [[CALYPSO-66b9287a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 159/103=1.54 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +74.49% (need +50..+300), 1h +243% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.35 (need >=0.82)
- [[Rule F3]] PASS: liq $39,512 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 159/103=1.54 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.44 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 36.943%, max drawdown -32.564%, 30m change -14.431%, first touch SL, hypothetical exit STOP -16.867% → LOSS
