---
near_miss: "NM-0131"
symbol: "FAI"
contract: "0x8d378a3Ed616b170765349F7780323fe342D3EEd"
detected_at: "2026-12-04T09:08:21-05:00"
failed_check: "F4"
failed_detail: "buys/sells 197/101=1.95 (need >=2)"
margin_diff: -0.05
margin_diff_pct: -2.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: 0.0
chg_30m_pct: 0.0
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.98
hypothetical_outcome: "LOSS"
smart_wallet_count: 50
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0131 FAI

Coin: [[FAI-8d373eed]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 197/101=1.95 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +54.99% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 2.28 (need >=0.82)
- [[Rule F3]] PASS: liq $43,907 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 197/101=1.95 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.18 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 0.0%, max drawdown 0.0%, 30m change 0.0%, first touch neither, hypothetical exit F6_TIME -1.98% → LOSS
