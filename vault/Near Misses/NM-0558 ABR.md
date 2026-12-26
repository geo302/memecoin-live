---
near_miss: "NM-0558"
symbol: "ABR"
contract: "0xfd8f11d26B2FC1E44f93C4F1acf68fb01b25e17e"
detected_at: "2026-12-13T00:23:49-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.35 (need >=0.82)"
margin_diff: -0.47
margin_diff_pct: -57.32
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 17.394
max_drawdown_pct: 0.0
chg_30m_pct: 17.394
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -0.11
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-0558 ABR

Coin: [[ABR-fd8fe17e]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.35 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +127% (need +50..+300), 1h +127% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.35 (need >=0.82)
- [[Rule F3]] PASS: liq $59,929 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 56/4=14.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 19.35 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 17.394%, max drawdown 0.0%, 30m change 17.394%, first touch neither, hypothetical exit F6_TIME -0.11% → LOSS
