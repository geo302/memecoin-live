---
near_miss: "NM-3778"
symbol: "Zetched"
contract: "0x1ecAe820a2c8d0213b1AA72f0CEC2EadC2705261"
detected_at: "2026-12-23T03:43:00-05:00"
failed_check: "F4"
failed_detail: "buys/sells 76/58=1.31 (need >=2)"
margin_diff: -0.69
margin_diff_pct: -34.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 3.436
max_drawdown_pct: 0.0
chg_30m_pct: 3.436
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 1.388
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3778 Zetched

Coin: [[Zetched-1eca5261]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 76/58=1.31 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +252% (need +50..+300), 1h +252% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $42,856 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 76/58=1.31 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.54 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 3.436%, max drawdown 0.0%, 30m change 3.436%, first touch neither, hypothetical exit F6_TIME 1.388% → WIN
