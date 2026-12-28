---
near_miss: "NM-0452"
symbol: "ENERGY"
contract: "0xB2000000000000000000000325187E85d5eCC353"
detected_at: "2026-12-12T02:07:09-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.47 (need >=0.82)"
margin_diff: -0.345
margin_diff_pct: -42.07
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 355.386
max_drawdown_pct: 0.0
chg_30m_pct: 327.953
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 38.864
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0452 ENERGY

Coin: [[ENERGY-b200c353]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.47 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +137% (need +50..+300), 1h +137% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.47 (need >=0.82)
- [[Rule F3]] PASS: liq $30,625 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 36/9=4.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 17.47 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 355.386%, max drawdown 0.0%, 30m change 327.953%, first touch TP, hypothetical exit TP 38.864% → WIN
