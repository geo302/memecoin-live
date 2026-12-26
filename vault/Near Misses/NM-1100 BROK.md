---
near_miss: "NM-1100"
symbol: "BROK"
contract: "0xdD732F8dfca9F6f15Cd248FEfe1Bd7A737cf6CF2"
detected_at: "2026-12-16T12:26:13-05:00"
failed_check: "F4"
failed_detail: "buys/sells 84/71=1.18 (need >=2)"
margin_diff: -0.817
margin_diff_pct: -40.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 27.006
max_drawdown_pct: 0.0
chg_30m_pct: 27.006
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 24.491
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1100 BROK

Coin: [[BROK-dd736cf2]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 84/71=1.18 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +182% (need +50..+300), 1h +182% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.99 (need >=0.82)
- [[Rule F3]] PASS: liq $33,243 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 84/71=1.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.36 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 27.006%, max drawdown 0.0%, 30m change 27.006%, first touch TP, hypothetical exit TP 24.491% → WIN
