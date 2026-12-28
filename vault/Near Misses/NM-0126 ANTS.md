---
near_miss: "NM-0126"
symbol: "ANTS"
contract: "0x707367Fb4b97F63eB1aB5C252b02580ddEbe604E"
detected_at: "2026-12-04T04:52:43-05:00"
failed_check: "F3"
failed_detail: "liq $20,083 (need >=$30,000; filter (c) >=$20,000 ok)"
margin_diff: -9917
margin_diff_pct: -33.06
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 74.845
max_drawdown_pct: -5.101
chg_30m_pct: 74.845
tp_before_sl: true
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -3.964
hypothetical_outcome: "LOSS"
smart_wallet_count: 43
tags: ["near-miss", "failed/F3", "loss"]
---
# Near miss NM-0126 ANTS

Coin: [[ANTS-7073604e]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $20,083 (need >=$30,000; filter (c) >=$20,000 ok)

## All checks
- [[Rule F1]] PASS: 5m +91.35% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] FAIL: liq $20,083 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 86/42=2.05 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.95 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 74.845%, max drawdown -5.101%, 30m change 74.845%, first touch TP, hypothetical exit BREAKEVEN -3.964% → LOSS
