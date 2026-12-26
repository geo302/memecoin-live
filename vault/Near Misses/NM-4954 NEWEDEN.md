---
near_miss: "NM-4954"
symbol: "NEWEDEN"
contract: "0xb20000000000000000000047dE9C5F5965D46E27"
detected_at: "2026-12-26T01:33:09-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.45 (need >=0.82)"
margin_diff: -0.371
margin_diff_pct: -45.24
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 54.165
max_drawdown_pct: -13.527
chg_30m_pct: 5.225
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -15.239
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-4954 NEWEDEN

Coin: [[NEWEDEN-b2006e27]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.45 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +121% (need +50..+300), 1h +121% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.45 (need >=0.82)
- [[Rule F3]] PASS: liq $30,763 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 28/7=4.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 17.45 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 54.165%, max drawdown -13.527%, 30m change 5.225%, first touch SL, hypothetical exit STOP -15.239% → LOSS
