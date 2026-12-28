---
near_miss: "NM-4893"
symbol: "startup"
contract: "0xFea8a04B24E97834df81AAA809C2F659EB01bBfe"
detected_at: "2026-12-25T22:40:57-05:00"
failed_check: "F4"
failed_detail: "buys/sells 63/49=1.29 (need >=2)"
margin_diff: -0.714
margin_diff_pct: -35.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 42.082
max_drawdown_pct: 0.0
chg_30m_pct: 42.082
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 28.94
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4893 startup

Coin: [[startup-fea8bbfe]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 63/49=1.29 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +165% (need +50..+300), 1h +165% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $38,502 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 63/49=1.29 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.49 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 42.082%, max drawdown 0.0%, 30m change 42.082%, first touch TP, hypothetical exit TP 28.94% → WIN
