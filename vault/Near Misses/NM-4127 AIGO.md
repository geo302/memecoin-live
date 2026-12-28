---
near_miss: "NM-4127"
symbol: "AIGO"
contract: "0xB2000000000000000000003F5E002f7FAd5e324e"
detected_at: "2026-12-24T01:36:39-05:00"
failed_check: "F4"
failed_detail: "buys/sells 403/261=1.54 (need >=2)"
margin_diff: -0.456
margin_diff_pct: -22.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 12.842
max_drawdown_pct: -19.114
chg_30m_pct: 12.494
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -16.52
hypothetical_outcome: "LOSS"
smart_wallet_count: 80
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4127 AIGO

Coin: [[AIGO-b200324e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 403/261=1.54 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +50.31% (need +50..+300), 1h +1200% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.40 (need >=0.82)
- [[Rule F3]] PASS: liq $96,047 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 403/261=1.54 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.49 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, hp n/r]

## 30-minute tracking
status done, max gain 12.842%, max drawdown -19.114%, 30m change 12.494%, first touch SL, hypothetical exit STOP -16.52% → LOSS
