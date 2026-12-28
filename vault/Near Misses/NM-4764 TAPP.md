---
near_miss: "NM-4764"
symbol: "TAPP"
contract: "0x6Fbc8C8ED4E0cbBF909Be5E62f2856Ad9AA979E5"
detected_at: "2026-12-25T15:45:04-05:00"
failed_check: "F4"
failed_detail: "buys/sells 65/51=1.27 (need >=2)"
margin_diff: -0.725
margin_diff_pct: -36.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 28.195
max_drawdown_pct: 0.0
chg_30m_pct: 28.195
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 25.656
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4764 TAPP

Coin: [[TAPP-6fbc79e5]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 65/51=1.27 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +188% (need +50..+300), 1h +188% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $40,202 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 65/51=1.27 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.47 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 28.195%, max drawdown 0.0%, 30m change 28.195%, first touch TP, hypothetical exit TP 25.656% → WIN
