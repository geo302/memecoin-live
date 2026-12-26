---
near_miss: "NM-3247"
symbol: "DUKE"
contract: "0xb200000000000000000000cb98FF59c66b623511"
detected_at: "2026-12-21T19:10:30-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.46 (need >=0.82)"
margin_diff: -0.363
margin_diff_pct: -44.27
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 59.432
max_drawdown_pct: -10.32
chg_30m_pct: 53.491
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -12.095
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-3247 DUKE

Coin: [[DUKE-b2003511]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.46 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +184% (need +50..+300), 1h +184% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.46 (need >=0.82)
- [[Rule F3]] PASS: liq $35,250 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 30/8=3.75 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 16.96 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 59.432%, max drawdown -10.32%, 30m change 53.491%, first touch SL, hypothetical exit STOP -12.095% → LOSS
