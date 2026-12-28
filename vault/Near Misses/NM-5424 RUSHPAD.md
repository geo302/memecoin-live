---
near_miss: "NM-5424"
symbol: "RUSHPAD"
contract: "0x5dcC886dE8414e0876b3eCdcc5Cf52b631DBc056"
detected_at: "2026-12-27T17:56:27-05:00"
failed_check: "F4"
failed_detail: "buys/sells 132/101=1.31 (need >=2)"
margin_diff: -0.693
margin_diff_pct: -34.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -7.628
chg_30m_pct: -7.628
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -9.457
hypothetical_outcome: "LOSS"
smart_wallet_count: 34
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-5424 RUSHPAD

Coin: [[RUSHPAD-5dccc056]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 132/101=1.31 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +283% (need +50..+300), 1h +283% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.47 (need >=0.82)
- [[Rule F3]] PASS: liq $46,634 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 132/101=1.31 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.09 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -7.628%, 30m change -7.628%, first touch neither, hypothetical exit F6_TIME -9.457% → LOSS
