---
near_miss: "NM-3262"
symbol: "GOOSE"
contract: "0xB20000000000000000000095Ef53c7b77D9a7E68"
detected_at: "2026-12-21T20:13:56-05:00"
failed_check: "F4"
failed_detail: "buys/sells 197/114=1.73 (need >=2)"
margin_diff: -0.272
margin_diff_pct: -13.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 74.57
max_drawdown_pct: -10.997
chg_30m_pct: 74.57
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -12.759
hypothetical_outcome: "LOSS"
smart_wallet_count: 80
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3262 GOOSE

Coin: [[GOOSE-b2007e68]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 197/114=1.73 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +83.08% (need +50..+300), 1h +683% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.46 (need >=0.82)
- [[Rule F3]] PASS: liq $68,275 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 197/114=1.73 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.92 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 74.57%, max drawdown -10.997%, 30m change 74.57%, first touch SL, hypothetical exit STOP -12.759% → LOSS
