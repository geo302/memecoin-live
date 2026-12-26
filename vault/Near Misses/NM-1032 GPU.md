---
near_miss: "NM-1032"
symbol: "GPU"
contract: "0xdf01bf640296dc4c220A274eaE653f9F2Fa748f4"
detected_at: "2026-12-16T06:00:18-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/70=1.16 (need >=2)"
margin_diff: -0.843
margin_diff_pct: -42.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 14.012
max_drawdown_pct: 0.0
chg_30m_pct: 1.983
tp_before_sl: false
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -0.036
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1032 GPU

Coin: [[GPU-df0148f4]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/70=1.16 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +204% (need +50..+300), 1h +204% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $35,883 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/70=1.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.18 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 14.012%, max drawdown 0.0%, 30m change 1.983%, first touch neither, hypothetical exit BREAKEVEN -0.036% → LOSS
