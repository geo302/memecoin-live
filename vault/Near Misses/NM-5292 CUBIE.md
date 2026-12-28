---
near_miss: "NM-5292"
symbol: "CUBIE"
contract: "0xb20000000000000000000000aA086159E9D85b9B"
detected_at: "2026-12-26T20:57:28-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.25 (need >=0.82)"
margin_diff: -0.574
margin_diff_pct: -70.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 50.223
max_drawdown_pct: -14.642
chg_30m_pct: 50.223
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -15.925
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-5292 CUBIE

Coin: [[CUBIE-b2005b9b]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.25 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +113% (need +50..+300), 1h +113% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.25 (need >=0.82)
- [[Rule F3]] PASS: liq $30,455 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 28/5=5.60 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 19.25 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 50.223%, max drawdown -14.642%, 30m change 50.223%, first touch SL, hypothetical exit STOP -15.925% → LOSS
