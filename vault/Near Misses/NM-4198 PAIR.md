---
near_miss: "NM-4198"
symbol: "PAIR"
contract: "0x750094b9186635ed1f0B9fc23196e27966682a59"
detected_at: "2026-12-24T05:14:14-05:00"
failed_check: "F4"
failed_detail: "buys/sells 84/68=1.24 (need >=2)"
margin_diff: -0.765
margin_diff_pct: -38.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 35.301
max_drawdown_pct: 0.0
chg_30m_pct: 35.301
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 32.622
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4198 PAIR

Coin: [[PAIR-75002a59]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 84/68=1.24 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +168% (need +50..+300), 1h +168% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.13 (need >=0.82)
- [[Rule F3]] PASS: liq $40,008 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 84/68=1.24 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.6 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 35.301%, max drawdown 0.0%, 30m change 35.301%, first touch TP, hypothetical exit TP 32.622% → WIN
