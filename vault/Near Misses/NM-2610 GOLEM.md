---
near_miss: "NM-2610"
symbol: "GOLEM"
contract: "0x8F57f3487B68a5f5bb8eC49F5B0d780E0faF4243"
detected_at: "2026-12-20T03:56:19-05:00"
failed_check: "F4"
failed_detail: "buys/sells 95/85=1.12 (need >=2)"
margin_diff: -0.882
margin_diff_pct: -44.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.457
max_drawdown_pct: 0.0
chg_30m_pct: 0.457
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.532
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2610 GOLEM

Coin: [[GOLEM-8f574243]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 95/85=1.12 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +276% (need +50..+300), 1h +276% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $45,194 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 95/85=1.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.17 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 0.457%, max drawdown 0.0%, 30m change 0.457%, first touch neither, hypothetical exit F6_TIME -1.532% → LOSS
