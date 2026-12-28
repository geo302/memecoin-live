---
near_miss: "NM-0119"
symbol: "CAR"
contract: "0x45ca9c328A31E31F24f86882b403Af9A5cd9D1cf"
detected_at: "2026-12-03T22:39:01-05:00"
failed_check: "F1"
failed_detail: "5m +798% (need +50..+150)"
margin_diff: 648.0
margin_diff_pct: 432.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 192.882
max_drawdown_pct: -11.892
chg_30m_pct: 147.222
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -13.637
hypothetical_outcome: "LOSS"
smart_wallet_count: 0
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0119 CAR

Coin: [[CAR-45cad1cf]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +798% (need +50..+150)

## All checks
- [[Rule F1]] FAIL: 5m +798% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 1.11 (need >=0.82)
- [[Rule F3]] PASS: liq $32,012 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 65/23=2.83 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.76 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 192.882%, max drawdown -11.892%, 30m change 147.222%, first touch SL, hypothetical exit STOP -13.637% → LOSS
