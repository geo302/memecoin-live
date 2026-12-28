---
near_miss: "NM-0693"
symbol: "ENERGY"
contract: "0xdb48e72A9816337E9DF3D7E773C93722E1f60728"
detected_at: "2026-12-14T02:57:27-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.77 (need >=0.82)"
margin_diff: -0.051
margin_diff_pct: -6.22
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 175.854
max_drawdown_pct: 0.0
chg_30m_pct: 114.376
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 30.39
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0693 ENERGY

Coin: [[ENERGY-db480728]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.77 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +159% (need +50..+300), 1h +159% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.77 (need >=0.82)
- [[Rule F3]] PASS: liq $23,067 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 45/21=2.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.05 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 175.854%, max drawdown 0.0%, 30m change 114.376%, first touch TP, hypothetical exit TP 30.39% → WIN
