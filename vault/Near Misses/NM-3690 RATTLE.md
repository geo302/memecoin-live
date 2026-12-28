---
near_miss: "NM-3690"
symbol: "RATTLE"
contract: "0xB20000000000000000000002b1DD9D2eeB492975"
detected_at: "2026-12-22T22:13:05-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.38 (need >=0.82)"
margin_diff: -0.444
margin_diff_pct: -54.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 12.747
max_drawdown_pct: 0.0
chg_30m_pct: 12.747
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 10.515
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-3690 RATTLE

Coin: [[RATTLE-b2002975]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.38 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +186% (need +50..+300), 1h +186% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.38 (need >=0.82)
- [[Rule F3]] PASS: liq $72,826 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 30/3=10.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 19.38 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 12.747%, max drawdown 0.0%, 30m change 12.747%, first touch neither, hypothetical exit TIME_30M 10.515% → WIN
