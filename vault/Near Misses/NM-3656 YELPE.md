---
near_miss: "NM-3656"
symbol: "YELPE"
contract: "0xa2bB6bc4f5877392d36B1112FA900863019C99E4"
detected_at: "2026-12-22T20:29:43-05:00"
failed_check: "F4"
failed_detail: "buys/sells 72/66=1.09 (need >=2)"
margin_diff: -0.909
margin_diff_pct: -45.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 36.275
max_drawdown_pct: 0.0
chg_30m_pct: 36.275
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 33.576
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3656 YELPE

Coin: [[YELPE-a2bb99e4]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 72/66=1.09 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +167% (need +50..+300), 1h +167% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.03 (need >=0.82)
- [[Rule F3]] PASS: liq $37,438 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 72/66=1.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.21 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 36.275%, max drawdown 0.0%, 30m change 36.275%, first touch TP, hypothetical exit TP 33.576% → WIN
