---
near_miss: "NM-4157"
symbol: "RATTLE"
contract: "0xb200000000000000000000906747fda9E4b2e7DA"
detected_at: "2026-12-24T03:16:26-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.42 (need >=0.82)"
margin_diff: -0.401
margin_diff_pct: -48.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 157.799
max_drawdown_pct: 0.0
chg_30m_pct: 117.261
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 24.589
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-4157 RATTLE

Coin: [[RATTLE-b200e7da]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.42 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +243% (need +50..+300), 1h +243% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.42 (need >=0.82)
- [[Rule F3]] PASS: liq $42,369 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 39/3=13.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 19.42 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 157.799%, max drawdown 0.0%, 30m change 117.261%, first touch TP, hypothetical exit TP 24.589% → WIN
