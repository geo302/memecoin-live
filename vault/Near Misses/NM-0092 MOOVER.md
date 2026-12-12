---
near_miss: "NM-0092"
symbol: "MOOVER"
contract: "0xb200000000000000000000C3caA515f747F7fF01"
detected_at: "2026-12-01T14:50:52-05:00"
failed_check: "F3"
failed_detail: "liq $12,305 (need >=$30,000; filter (c) >=$20,000 FAIL)"
margin_diff: -17695
margin_diff_pct: -58.98
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 304.08
max_drawdown_pct: -19.367
chg_30m_pct: 18.331
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -20.963
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F3", "loss"]
---
# Near miss NM-0092 MOOVER

Coin: [[MOOVER-b200ff01]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $12,305 (need >=$30,000; filter (c) >=$20,000 FAIL)

## All checks
- [[Rule F1]] PASS: 5m +105% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] FAIL: liq $12,305 (need >=$30,000; filter (c) >=$20,000 FAIL)
- [[Rule F4]] PASS: buys/sells 73/10=7.30 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.84 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 304.08%, max drawdown -19.367%, 30m change 18.331%, first touch SL, hypothetical exit STOP -20.963% → LOSS
