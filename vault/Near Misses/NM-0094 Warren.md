---
near_miss: "NM-0094"
symbol: "Warren"
contract: "0x89554a1329eA31fe28bF8365E522E01FfB251239"
detected_at: "2026-12-01T22:53:18-05:00"
failed_check: "F1"
failed_detail: "5m +538% (need +50..+150)"
margin_diff: 388.0
margin_diff_pct: 258.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 97.814
max_drawdown_pct: -53.355
chg_30m_pct: 86.056
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -54.278
hypothetical_outcome: "LOSS"
smart_wallet_count: 33
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0094 Warren

Coin: [[Warren-89551239]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +538% (need +50..+150)

## All checks
- [[Rule F1]] FAIL: 5m +538% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 1.29 (need >=0.82)
- [[Rule F3]] PASS: liq $40,721 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 75/25=3.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 16.29 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 97.814%, max drawdown -53.355%, 30m change 86.056%, first touch SL, hypothetical exit STOP -54.278% → LOSS
