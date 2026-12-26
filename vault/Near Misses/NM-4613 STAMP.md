---
near_miss: "NM-4613"
symbol: "STAMP"
contract: "0x113462411F0141E5861EDCea8dA7353F3B44bcc5"
detected_at: "2026-12-25T05:17:33-05:00"
failed_check: "F4"
failed_detail: "buys/sells 95/78=1.22 (need >=2)"
margin_diff: -0.782
margin_diff_pct: -39.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: 0.0
chg_30m_pct: 0.0
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.98
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4613 STAMP

Coin: [[STAMP-1134bcc5]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 95/78=1.22 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +286% (need +50..+300), 1h +286% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.28 (need >=0.82)
- [[Rule F3]] PASS: liq $47,185 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 95/78=1.22 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.72 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 0.0%, max drawdown 0.0%, 30m change 0.0%, first touch neither, hypothetical exit F6_TIME -1.98% → LOSS
