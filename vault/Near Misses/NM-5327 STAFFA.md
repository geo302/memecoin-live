---
near_miss: "NM-5327"
symbol: "STAFFA"
contract: "0xB200000000000000000000c3c3FdFDAC4DE7cD75"
detected_at: "2026-12-26T23:02:27-05:00"
failed_check: "F4"
failed_detail: "buys/sells 471/410=1.15 (need >=2)"
margin_diff: -0.851
margin_diff_pct: -42.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 16.635
max_drawdown_pct: -18.9
chg_30m_pct: 11.466
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -20.506
hypothetical_outcome: "LOSS"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-5327 STAFFA

Coin: [[STAFFA-b200cd75]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 471/410=1.15 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +51.19% (need +50..+300), 1h +279% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 5.07 (need >=0.82)
- [[Rule F3]] PASS: liq $66,241 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 471/410=1.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.3 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, hp n/r]

## 30-minute tracking
status done, max gain 16.635%, max drawdown -18.9%, 30m change 11.466%, first touch SL, hypothetical exit STOP -20.506% → LOSS
