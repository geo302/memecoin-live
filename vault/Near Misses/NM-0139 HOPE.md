---
near_miss: "NM-0139"
symbol: "HOPE"
contract: "0xB2000000000000000000005BE3D26B11370C3900"
detected_at: "2026-12-05T03:02:07-05:00"
failed_check: "F4"
failed_detail: "buys/sells 597/395=1.51 (need >=2)"
margin_diff: -0.489
margin_diff_pct: -24.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 36.196
max_drawdown_pct: -84.586
chg_30m_pct: -84.586
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -12.804
hypothetical_outcome: "LOSS"
smart_wallet_count: 80
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0139 HOPE

Coin: [[HOPE-b2003900]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 597/395=1.51 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +59.61% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 6.42 (need >=0.82)
- [[Rule F3]] PASS: liq $53,607 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 597/395=1.51 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.02 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, hp n/r]

## 30-minute tracking
status done, max gain 36.196%, max drawdown -84.586%, 30m change -84.586%, first touch SL, hypothetical exit STOP -12.804% → LOSS
