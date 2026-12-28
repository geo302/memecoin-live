---
near_miss: "NM-1463"
symbol: "CLANK"
contract: "0x8f43fe9C531E6738b60C5924Cb321De51a9AA8Ce"
detected_at: "2026-12-17T13:19:30-05:00"
failed_check: "F4"
failed_detail: "buys/sells 134/101=1.33 (need >=2)"
margin_diff: -0.673
margin_diff_pct: -33.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 20.191
max_drawdown_pct: -22.155
chg_30m_pct: -14.761
tp_before_sl: false
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -1.274
hypothetical_outcome: "LOSS"
smart_wallet_count: 80
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1463 CLANK

Coin: [[CLANK-8f43a8ce]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 134/101=1.33 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +77.93% (need +50..+300), 1h +121% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.36 (need >=0.82)
- [[Rule F3]] PASS: liq $41,525 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 134/101=1.33 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.01 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, top10 19.1%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 20.191%, max drawdown -22.155%, 30m change -14.761%, first touch SL, hypothetical exit BREAKEVEN -1.274% → LOSS
