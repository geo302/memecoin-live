---
near_miss: "NM-2658"
symbol: "QUADRA"
contract: "0xb200000000000000000000ED50e71989B7B81B76"
detected_at: "2026-12-20T06:52:48-05:00"
failed_check: "F4"
failed_detail: "buys/sells 135/108=1.25 (need >=2)"
margin_diff: -0.75
margin_diff_pct: -37.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 9.837
max_drawdown_pct: -32.507
chg_30m_pct: -3.033
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -22.208
hypothetical_outcome: "LOSS"
smart_wallet_count: 79
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2658 QUADRA

Coin: [[QUADRA-b2001b76]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 135/108=1.25 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +57.5% (need +50..+300), 1h +105% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.20 (need >=0.82)
- [[Rule F3]] PASS: liq $65,796 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 135/108=1.25 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.7 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, top10 23.5%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 9.837%, max drawdown -32.507%, 30m change -3.033%, first touch SL, hypothetical exit STOP -22.208% → LOSS
