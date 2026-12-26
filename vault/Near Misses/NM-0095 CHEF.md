---
near_miss: "NM-0095"
symbol: "CHEF"
contract: "0x0Dc90bEAEd73509dDBE51336488bdD3aa6a5B2eb"
detected_at: "2026-12-02T03:43:47-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.74 (need >=0.82)"
margin_diff: -0.083
margin_diff_pct: -10.12
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 237.394
max_drawdown_pct: -10.65
chg_30m_pct: 193.574
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -12.42
hypothetical_outcome: "LOSS"
smart_wallet_count: 23
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-0095 CHEF

Coin: [[CHEF-0dc9b2eb]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.74 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +105% (need +50..+150)
- [[Rule F2]] FAIL: vol1h/liq 0.74 (need >=0.82)
- [[Rule F3]] PASS: liq $33,010 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 57/22=2.59 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.92 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 237.394%, max drawdown -10.65%, 30m change 193.574%, first touch SL, hypothetical exit STOP -12.42% → LOSS
