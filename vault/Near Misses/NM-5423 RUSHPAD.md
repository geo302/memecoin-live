---
near_miss: "NM-5423"
symbol: "RUSHPAD"
contract: "0x3818A3392B117821e80E8B5868AcC9AC0d751401"
detected_at: "2026-12-27T17:51:08-05:00"
failed_check: "F4"
failed_detail: "buys/sells 86/79=1.09 (need >=2)"
margin_diff: -0.911
margin_diff_pct: -45.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -47.879
chg_30m_pct: -47.879
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -23.225
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-5423 RUSHPAD

Coin: [[RUSHPAD-38181401]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 86/79=1.09 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +115% (need +50..+300), 1h +115% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.45 (need >=0.82)
- [[Rule F3]] PASS: liq $34,894 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 86/79=1.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.63 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -47.879%, 30m change -47.879%, first touch SL, hypothetical exit STOP -23.225% → LOSS
