---
near_miss: "NM-4833"
symbol: "PEPE++"
contract: "0x2f563c9B2332b8Dc126e88A561b4eC169dfe3514"
detected_at: "2026-12-25T19:47:04-05:00"
failed_check: "F4"
failed_detail: "buys/sells 65/48=1.35 (need >=2)"
margin_diff: -0.646
margin_diff_pct: -32.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 7.091
max_drawdown_pct: 0.0
chg_30m_pct: 7.091
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 4.97
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4833 PEPE

Coin: [[PEPE-2f563514]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 65/48=1.35 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +200% (need +50..+300), 1h +200% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $41,356 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 65/48=1.35 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.63 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 7.091%, max drawdown 0.0%, 30m change 7.091%, first touch neither, hypothetical exit F6_TIME 4.97% → WIN
