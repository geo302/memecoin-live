---
near_miss: "NM-4286"
symbol: "Toys"
contract: "0xbd618B9919782284377E51CaeE48F32581a37D61"
detected_at: "2026-12-24T10:13:42-05:00"
failed_check: "F4"
failed_detail: "buys/sells 75/59=1.27 (need >=2)"
margin_diff: -0.729
margin_diff_pct: -36.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 7.175
max_drawdown_pct: 0.0
chg_30m_pct: 7.175
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 5.053
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4286 Toys

Coin: [[Toys-bd617d61]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 75/59=1.27 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +233% (need +50..+300), 1h +233% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.90 (need >=0.82)
- [[Rule F3]] PASS: liq $43,815 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 75/59=1.27 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.45 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 7.175%, max drawdown 0.0%, 30m change 7.175%, first touch neither, hypothetical exit F6_TIME 5.053% → WIN
