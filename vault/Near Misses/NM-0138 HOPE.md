---
near_miss: "NM-0138"
symbol: "HOPE"
contract: "0xB2000000000000000000005BE3D26B11370C3900"
detected_at: "2026-12-05T02:18:30-05:00"
failed_check: "F7"
failed_detail: "F7 FAIL NO_DATA: safety not verified, blocking (missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]"
margin_diff: null
margin_diff_pct: null
f7_status: "FAIL"
tracking_status: "done"
max_gain_pct: 91.964
max_drawdown_pct: -22.247
chg_30m_pct: 48.065
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -23.787
hypothetical_outcome: "LOSS"
smart_wallet_count: 80
tags: ["near-miss", "failed/F7", "loss"]
---
# Near miss NM-0138 HOPE

Coin: [[HOPE-b2003900]]  ·  Failed only: [[Rule F7]]  ·  [[Near Misses]]

Never traded. Failed **F7**: F7 FAIL NO_DATA: safety not verified, blocking (missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## All checks
- [[Rule F1]] PASS: 5m +149% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 1.37 (need >=0.82)
- [[Rule F3]] PASS: liq $40,616 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 157/75=2.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.56 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] FAIL: F7 FAIL NO_DATA: safety not verified, blocking (missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 91.964%, max drawdown -22.247%, 30m change 48.065%, first touch SL, hypothetical exit STOP -23.787% → LOSS
