---
near_miss: "NM-0707"
symbol: "BUNKER"
contract: "0xb2000000000000000000001EfF7E36851618DDf2"
detected_at: "2026-12-14T08:25:48-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.36 (need >=0.82)"
margin_diff: -0.465
margin_diff_pct: -56.71
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 242.028
max_drawdown_pct: 0.0
chg_30m_pct: 211.024
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 115.142
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0707 BUNKER

Coin: [[BUNKER-b200ddf2]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.36 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +180% (need +50..+300), 1h +180% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.36 (need >=0.82)
- [[Rule F3]] PASS: liq $35,518 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 44/14=3.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.64 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 242.028%, max drawdown 0.0%, 30m change 211.024%, first touch TP, hypothetical exit TP 115.142% → WIN
