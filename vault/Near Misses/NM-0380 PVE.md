---
near_miss: "NM-0380"
symbol: "PVE"
contract: "0x529556440BD05E96344698095d1B2C56A3641094"
detected_at: "2026-12-10T05:54:51-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.60 (need >=0.82)"
margin_diff: -0.219
margin_diff_pct: -26.71
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 3.929
max_drawdown_pct: 0.0
chg_30m_pct: 3.929
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 1.871
hypothetical_outcome: "WIN"
smart_wallet_count: 49
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0380 PVE

Coin: [[PVE-52951094]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.60 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +132% (need +50..+300), 1h +263% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.60 (need >=0.82)
- [[Rule F3]] PASS: liq $22,439 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 92/43=2.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.88 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 3.929%, max drawdown 0.0%, 30m change 3.929%, first touch neither, hypothetical exit F6_TIME 1.871% → WIN
