---
near_miss: "NM-5119"
symbol: "FRIED"
contract: "0x41083f80888a19054dc37c742e74ab6435aa5a19"
detected_at: "2026-12-26T11:49:20-05:00"
failed_check: "F4"
failed_detail: "buys/sells 85/45=1.89 (need >=2)"
margin_diff: -0.111
margin_diff_pct: -5.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 49.278
max_drawdown_pct: -28.728
chg_30m_pct: 49.278
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -30.139
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-5119 FRIED

Coin: [[FRIED-41085a19]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 85/45=1.89 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +166.09% (need +50..+300), 1h +166.09% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.07 (need >=0.82)
- [[Rule F3]] PASS: liq $29,279 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 85/45=1.89 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.85 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 49.278%, max drawdown -28.728%, 30m change 49.278%, first touch SL, hypothetical exit STOP -30.139% → LOSS
