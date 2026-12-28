---
near_miss: "NM-0718"
symbol: "ABR"
contract: "0xCf6e3272Ab3D0B6cff9871FC17146Ec0372b2298"
detected_at: "2026-12-14T13:32:53-05:00"
failed_check: "F4"
failed_detail: "buys/sells 320/196=1.63 (need >=2)"
margin_diff: -0.367
margin_diff_pct: -18.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 9.99
max_drawdown_pct: -25.341
chg_30m_pct: -20.912
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -11.381
hypothetical_outcome: "LOSS"
smart_wallet_count: 80
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0718 ABR

Coin: [[ABR-cf6e2298]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 320/196=1.63 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +54.24% (need +50..+300), 1h +197% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.47 (need >=0.82)
- [[Rule F3]] PASS: liq $81,863 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 320/196=1.63 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.74 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 9.99%, max drawdown -25.341%, 30m change -20.912%, first touch SL, hypothetical exit STOP -11.381% → LOSS
