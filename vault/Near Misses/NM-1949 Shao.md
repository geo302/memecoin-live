---
near_miss: "NM-1949"
symbol: "Shao"
contract: "0x20F2Bc80aA5A7944bC783F7008937a591E6c80b9"
detected_at: "2026-12-18T19:10:37-05:00"
failed_check: "F4"
failed_detail: "buys/sells 84/75=1.12 (need >=2)"
margin_diff: -0.88
margin_diff_pct: -44.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -14.426
chg_30m_pct: -14.426
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -16.12
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1949 Shao

Coin: [[Shao-20f280b9]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 84/75=1.12 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +221% (need +50..+300), 1h +221% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.99 (need >=0.82)
- [[Rule F3]] PASS: liq $41,013 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 84/75=1.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.23 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -14.426%, 30m change -14.426%, first touch SL, hypothetical exit STOP -16.12% → LOSS
