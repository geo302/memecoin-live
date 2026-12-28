---
near_miss: "NM-2937"
symbol: "Basetch"
contract: "0xb2000000000000000000003867416c2eBe334dBa"
detected_at: "2026-12-20T21:01:22-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.71 (need >=0.82)"
margin_diff: -0.108
margin_diff_pct: -13.17
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 11.322
max_drawdown_pct: -26.018
chg_30m_pct: 8.065
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -13.762
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-2937 Basetch

Coin: [[Basetch-b2004dba]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.71 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +210% (need +50..+300), 1h +210% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.71 (need >=0.82)
- [[Rule F3]] PASS: liq $20,368 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 127/49=2.59 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.9 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 11.322%, max drawdown -26.018%, 30m change 8.065%, first touch SL, hypothetical exit STOP -13.762% → LOSS
