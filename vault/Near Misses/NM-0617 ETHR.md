---
near_miss: "NM-0617"
symbol: "ETHR"
contract: "0xB200000000000000000000BE1Fb432d16a475D90"
detected_at: "2026-12-13T09:36:55-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.43 (need >=0.82)"
margin_diff: -0.394
margin_diff_pct: -48.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 153.136
max_drawdown_pct: 0.0
chg_30m_pct: 150.257
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.244
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0617 ETHR

Coin: [[ETHR-b2005d90]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.43 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +229% (need +50..+300), 1h +229% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.43 (need >=0.82)
- [[Rule F3]] PASS: liq $40,469 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 38/14=2.71 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.85 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 153.136%, max drawdown 0.0%, 30m change 150.257%, first touch TP, hypothetical exit TP 19.244% → WIN
