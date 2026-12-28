---
near_miss: "NM-4025"
symbol: "CookingCat"
contract: "0x4c3134e9240B72b7BDb9c9AfC4d84cE03809D005"
detected_at: "2026-12-23T19:52:12-05:00"
failed_check: "F4"
failed_detail: "buys/sells 136/132=1.03 (need >=2)"
margin_diff: -0.97
margin_diff_pct: -48.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 36.864
max_drawdown_pct: -25.965
chg_30m_pct: -25.965
tp_before_sl: false
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: 0.861
hypothetical_outcome: "WIN"
smart_wallet_count: 80
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4025 CookingCat

Coin: [[CookingCat-4c31d005]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 136/132=1.03 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +68.31% (need +50..+300), 1h +100% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.89 (need >=0.82)
- [[Rule F3]] PASS: liq $42,122 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 136/132=1.03 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.95 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, hp n/r]

## 30-minute tracking
status done, max gain 36.864%, max drawdown -25.965%, 30m change -25.965%, first touch SL, hypothetical exit BREAKEVEN 0.861% → WIN
