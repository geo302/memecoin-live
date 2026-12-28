---
near_miss: "NM-5415"
symbol: "USOV"
contract: "0xe793ac2554658CC45B509b1c6277DF31eEe6a05c"
detected_at: "2026-12-27T16:58:20-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.62 (need >=0.82)"
margin_diff: -0.201
margin_diff_pct: -24.51
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 147.425
max_drawdown_pct: -25.236
chg_30m_pct: 147.425
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -26.717
hypothetical_outcome: "LOSS"
smart_wallet_count: 15
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-5415 USOV

Coin: [[USOV-e793a05c]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.62 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +107% (need +50..+300), 1h +107% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.62 (need >=0.82)
- [[Rule F3]] PASS: liq $29,765 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 32/11=2.91 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.44 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 147.425%, max drawdown -25.236%, 30m change 147.425%, first touch SL, hypothetical exit STOP -26.717% → LOSS
