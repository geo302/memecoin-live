---
near_miss: "NM-1964"
symbol: "TRD"
contract: "0xE82a310670fB69b901735347A6f49EE7dc728bA0"
detected_at: "2026-12-18T19:56:06-05:00"
failed_check: "F4"
failed_detail: "buys/sells 84/66=1.27 (need >=2)"
margin_diff: -0.727
margin_diff_pct: -36.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 13.834
max_drawdown_pct: -2.038
chg_30m_pct: 0.912
tp_before_sl: false
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -3.977
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1964 TRD

Coin: [[TRD-e82a8ba0]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 84/66=1.27 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +221% (need +50..+300), 1h +221% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] PASS: liq $41,591 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 84/66=1.27 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.48 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 13.834%, max drawdown -2.038%, 30m change 0.912%, first touch neither, hypothetical exit BREAKEVEN -3.977% → LOSS
