---
near_miss: "NM-4993"
symbol: "Freenet"
contract: "0x1058a1Cbf191cA07e5A3293B3659e876B97e70e2"
detected_at: "2026-12-26T03:57:11-05:00"
failed_check: "F4"
failed_detail: "buys/sells 64/49=1.31 (need >=2)"
margin_diff: -0.694
margin_diff_pct: -34.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 12.144
max_drawdown_pct: 0.0
chg_30m_pct: 12.144
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 9.923
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4993 Freenet

Coin: [[Freenet-105870e2]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 64/49=1.31 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +192% (need +50..+300), 1h +192% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $40,293 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 64/49=1.31 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.56 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 12.144%, max drawdown 0.0%, 30m change 12.144%, first touch neither, hypothetical exit TIME_30M 9.923% → WIN
