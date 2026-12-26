---
near_miss: "NM-5077"
symbol: "SCREENR"
contract: "0x589d029F956e73228068bA01963F3Fb5BC01F147"
detected_at: "2026-12-26T08:50:20-05:00"
failed_check: "F4"
failed_detail: "buys/sells 86/67=1.28 (need >=2)"
margin_diff: -0.716
margin_diff_pct: -35.8
f7_status: "PASS"
tracking_status: "tracking"
max_gain_pct: 2.381
max_drawdown_pct: 0.0
chg_30m_pct: null
tp_before_sl: null
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 0.354
hypothetical_outcome: null
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "tracking"]
---
# Near miss NM-5077 SCREENR

Coin: [[SCREENR-589df147]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 86/67=1.28 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +240% (need +50..+300), 1h +240% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.06 (need >=0.82)
- [[Rule F3]] PASS: liq $43,716 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 86/67=1.28 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.63 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status tracking, max gain 2.381%, max drawdown 0.0%, 30m change None%, first touch None, hypothetical exit F6_TIME 0.354% → tracking
