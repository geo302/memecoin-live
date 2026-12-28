---
near_miss: "NM-0417"
symbol: "FLOW"
contract: "0xb20000000000000000000080914c03F56eb62496"
detected_at: "2026-12-11T10:20:57-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.37 (need >=0.82)"
margin_diff: -0.449
margin_diff_pct: -54.76
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 145.046
max_drawdown_pct: -24.078
chg_30m_pct: 119.902
tp_before_sl: false
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -25.582
hypothetical_outcome: "LOSS"
smart_wallet_count: 4
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-0417 FLOW

Coin: [[FLOW-b2002496]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.37 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +231% (need +50..+300), 1h +231% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.37 (need >=0.82)
- [[Rule F3]] PASS: liq $37,440 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 28/5=5.60 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 19.37 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 145.046%, max drawdown -24.078%, 30m change 119.902%, first touch SL, hypothetical exit BREAKEVEN -25.582% → LOSS
