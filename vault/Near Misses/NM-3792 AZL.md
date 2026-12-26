---
near_miss: "NM-3792"
symbol: "AZL"
contract: "0x1A9DCd1e00Bf0d4371509467C56F02dc3c778A8c"
detected_at: "2026-12-23T04:44:15-05:00"
failed_check: "F4"
failed_detail: "buys/sells 492/333=1.48 (need >=2)"
margin_diff: -0.523
margin_diff_pct: -26.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: 0.0
chg_30m_pct: 0.0
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.98
hypothetical_outcome: "LOSS"
smart_wallet_count: 77
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3792 AZL

Coin: [[AZL-1a9d8a8c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 492/333=1.48 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +53.15% (need +50..+300), 1h +1631% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 4.39 (need >=0.82)
- [[Rule F3]] PASS: liq $55,670 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 492/333=1.48 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.95 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, hp n/r]

## 30-minute tracking
status done, max gain 0.0%, max drawdown 0.0%, 30m change 0.0%, first touch neither, hypothetical exit F6_TIME -1.98% → LOSS
