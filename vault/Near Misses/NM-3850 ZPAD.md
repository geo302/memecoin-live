---
near_miss: "NM-3850"
symbol: "ZPAD"
contract: "0xE0B7Ec2C78948fD700e6151928bb46513998c3d5"
detected_at: "2026-12-23T08:33:40-05:00"
failed_check: "F4"
failed_detail: "buys/sells 62/57=1.09 (need >=2)"
margin_diff: -0.912
margin_diff_pct: -45.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 23.256
max_drawdown_pct: 0.0
chg_30m_pct: 23.256
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.815
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3850 ZPAD

Coin: [[ZPAD-e0b7c3d5]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 62/57=1.09 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +134% (need +50..+300), 1h +134% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $34,755 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 62/57=1.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.05 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 23.256%, max drawdown 0.0%, 30m change 23.256%, first touch TP, hypothetical exit TP 20.815% → WIN
