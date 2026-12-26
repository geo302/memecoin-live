---
near_miss: "NM-2917"
symbol: "SOLC"
contract: "0xCE6d7F1b642Ad253BD103465547E2683A15565C2"
detected_at: "2026-12-20T19:39:44-05:00"
failed_check: "F4"
failed_detail: "buys/sells 89/74=1.20 (need >=2)"
margin_diff: -0.797
margin_diff_pct: -39.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 15.646
max_drawdown_pct: -5.568
chg_30m_pct: -5.568
tp_before_sl: false
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -7.438
hypothetical_outcome: "LOSS"
smart_wallet_count: 14
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2917 SOLC

Coin: [[SOLC-ce6d65c2]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 89/74=1.20 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +212% (need +50..+300), 1h +212% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.97 (need >=0.82)
- [[Rule F3]] PASS: liq $40,643 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 89/74=1.20 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.38 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 15.646%, max drawdown -5.568%, 30m change -5.568%, first touch neither, hypothetical exit BREAKEVEN -7.438% → LOSS
