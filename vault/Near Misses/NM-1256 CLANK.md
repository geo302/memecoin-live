---
near_miss: "NM-1256"
symbol: "CLANK"
contract: "0xB200000000000000000000B319B7c98a7AAE0ab2"
detected_at: "2026-12-17T00:19:43-05:00"
failed_check: "F4"
failed_detail: "buys/sells 110/72=1.53 (need >=2)"
margin_diff: -0.472
margin_diff_pct: -23.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 38.191
max_drawdown_pct: -19.463
chg_30m_pct: 6.568
tp_before_sl: false
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -16.124
hypothetical_outcome: "LOSS"
smart_wallet_count: 54
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1256 CLANK

Coin: [[CLANK-b2000ab2]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 110/72=1.53 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +51.82% (need +50..+300), 1h +348% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $45,192 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 110/72=1.53 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.89 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 38.191%, max drawdown -19.463%, 30m change 6.568%, first touch SL, hypothetical exit BREAKEVEN -16.124% → LOSS
