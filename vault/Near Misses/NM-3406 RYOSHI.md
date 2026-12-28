---
near_miss: "NM-3406"
symbol: "RYOSHI"
contract: "0x8194d7A1958e4E8ce39Bb518955871Fd42f5584c"
detected_at: "2026-12-22T04:34:02-05:00"
failed_check: "F4"
failed_detail: "buys/sells 83/62=1.34 (need >=2)"
margin_diff: -0.661
margin_diff_pct: -33.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 14.544
max_drawdown_pct: 0.0
chg_30m_pct: 1.699
tp_before_sl: false
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -0.315
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3406 RYOSHI

Coin: [[RYOSHI-8194584c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 83/62=1.34 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +239% (need +50..+300), 1h +239% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $40,876 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 83/62=1.34 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.59 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 14.544%, max drawdown 0.0%, 30m change 1.699%, first touch neither, hypothetical exit BREAKEVEN -0.315% → LOSS
