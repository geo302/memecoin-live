---
near_miss: "NM-3842"
symbol: "AIGO"
contract: "0xb20000000000000000000029F1AA763856Af2300"
detected_at: "2026-12-23T07:59:57-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.54 (need >=0.82)"
margin_diff: -0.283
margin_diff_pct: -34.51
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 387.105
max_drawdown_pct: -19.439
chg_30m_pct: 331.979
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -21.034
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-3842 AIGO

Coin: [[AIGO-b2002300]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.54 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +104% (need +50..+300), 1h +104% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.54 (need >=0.82)
- [[Rule F3]] PASS: liq $28,240 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 42/18=2.33 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.2 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 387.105%, max drawdown -19.439%, 30m change 331.979%, first touch SL, hypothetical exit STOP -21.034% → LOSS
