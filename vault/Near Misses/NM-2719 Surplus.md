---
near_miss: "NM-2719"
symbol: "Surplus"
contract: "0xb200000000000000000000f4728130c8f952cA01"
detected_at: "2026-12-20T10:10:57-05:00"
failed_check: "F4"
failed_detail: "buys/sells 237/179=1.32 (need >=2)"
margin_diff: -0.676
margin_diff_pct: -33.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -21.303
chg_30m_pct: -15.539
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -13.983
hypothetical_outcome: "LOSS"
smart_wallet_count: 80
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2719 Surplus

Coin: [[Surplus-b200ca01]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 237/179=1.32 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +59.99% (need +50..+300), 1h +509% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 3.63 (need >=0.82)
- [[Rule F3]] PASS: liq $36,093 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 237/179=1.32 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.65 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -21.303%, 30m change -15.539%, first touch SL, hypothetical exit STOP -13.983% → LOSS
