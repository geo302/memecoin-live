---
near_miss: "NM-0097"
symbol: "Basehead"
contract: "0x3b795FEC16cB97B1EBC3D3C0D2DcD369E5F9C215"
detected_at: "2026-12-02T09:37:30-05:00"
failed_check: "F3"
failed_detail: "liq $13,537 (need >=$30,000; filter (c) >=$20,000 FAIL)"
margin_diff: -16463
margin_diff_pct: -54.88
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: 0.0
chg_30m_pct: 0.0
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.98
hypothetical_outcome: "LOSS"
smart_wallet_count: 12
tags: ["near-miss", "failed/F3", "loss"]
---
# Near miss NM-0097 Basehead

Coin: [[Basehead-3b79c215]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $13,537 (need >=$30,000; filter (c) >=$20,000 FAIL)

## All checks
- [[Rule F1]] PASS: 5m +95.87% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 1.52 (need >=0.82)
- [[Rule F3]] FAIL: liq $13,537 (need >=$30,000; filter (c) >=$20,000 FAIL)
- [[Rule F4]] PASS: buys/sells 25/5=5.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.52 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 0.0%, max drawdown 0.0%, 30m change 0.0%, first touch neither, hypothetical exit F6_TIME -1.98% → LOSS
