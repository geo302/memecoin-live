---
near_miss: "NM-2245"
symbol: "WHOSRIGHT"
contract: "0x1Ed87674B4071D4fACac29a23469d5E567d1908C"
detected_at: "2026-12-19T09:14:13-05:00"
failed_check: "F4"
failed_detail: "buys/sells 563/312=1.80 (need >=2)"
margin_diff: -0.196
margin_diff_pct: -9.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 16.599
max_drawdown_pct: -44.501
chg_30m_pct: 0.629
tp_before_sl: false
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -20.796
hypothetical_outcome: "LOSS"
smart_wallet_count: 80
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2245 WHOSRIGHT

Coin: [[WHOSRIGHT-1ed8908c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 563/312=1.80 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +86.17% (need +50..+300), 1h +2700% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 4.87 (need >=0.82)
- [[Rule F3]] PASS: liq $83,878 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 563/312=1.80 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.61 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, hp n/r]

## 30-minute tracking
status done, max gain 16.599%, max drawdown -44.501%, 30m change 0.629%, first touch SL, hypothetical exit BREAKEVEN -20.796% → LOSS
