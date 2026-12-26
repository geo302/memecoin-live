---
near_miss: "NM-3216"
symbol: "DUKE"
contract: "0x6f152FC6208484DEC6Be3f3B934C2d3Ecf75DF0c"
detected_at: "2026-12-21T16:38:10-05:00"
failed_check: "F4"
failed_detail: "buys/sells 404/234=1.73 (need >=2)"
margin_diff: -0.274
margin_diff_pct: -13.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 33.361
max_drawdown_pct: -39.71
chg_30m_pct: 29.087
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -10.928
hypothetical_outcome: "LOSS"
smart_wallet_count: 79
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3216 DUKE

Coin: [[DUKE-6f15df0c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 404/234=1.73 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +51.06% (need +50..+300), 1h +2879% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.74 (need >=0.82)
- [[Rule F3]] PASS: liq $80,267 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 404/234=1.73 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.19 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 33.361%, max drawdown -39.71%, 30m change 29.087%, first touch SL, hypothetical exit STOP -10.928% → LOSS
