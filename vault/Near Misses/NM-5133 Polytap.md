---
near_miss: "NM-5133"
symbol: "Polytap"
contract: "0xc5a3f5544ff16f1ce169a1b8ec8ccd4e238e28a2"
detected_at: "2026-12-26T12:32:15-05:00"
failed_check: "F4"
failed_detail: "buys/sells 97/53=1.83 (need >=2)"
margin_diff: -0.17
margin_diff_pct: -8.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 18.382
max_drawdown_pct: 0.0
chg_30m_pct: 12.345
tp_before_sl: false
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -0.988
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-5133 Polytap

Coin: [[Polytap-c5a328a2]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 97/53=1.83 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +174.09% (need +50..+300), 1h +174.09% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.00 (need >=0.82)
- [[Rule F3]] PASS: liq $40,409 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 97/53=1.83 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.66 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 18.382%, max drawdown 0.0%, 30m change 12.345%, first touch neither, hypothetical exit BREAKEVEN -0.988% → LOSS
