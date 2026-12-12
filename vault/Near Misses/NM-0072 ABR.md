---
near_miss: "NM-0072"
symbol: "ABR"
contract: "0x63403829443Ef6DAB2324768a27d829a21E9f48F"
detected_at: "2026-11-29T20:04:31-05:00"
failed_check: "F1"
failed_detail: "5m +322% (need +50..+150)"
margin_diff: 172.0
margin_diff_pct: 114.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -13.035
chg_30m_pct: -6.018
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -14.757
hypothetical_outcome: "LOSS"
smart_wallet_count: 0
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0072 ABR

Coin: [[ABR-6340f48f]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +322% (need +50..+150)

## All checks
- [[Rule F1]] FAIL: 5m +322% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 0.90 (need >=0.82)
- [[Rule F3]] PASS: liq $30,961 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 63/31=2.03 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.97 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -13.035%, 30m change -6.018%, first touch SL, hypothetical exit STOP -14.757% → LOSS
