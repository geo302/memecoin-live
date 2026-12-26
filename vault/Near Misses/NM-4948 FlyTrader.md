---
near_miss: "NM-4948"
symbol: "FlyTrader"
contract: "0x952b9d8B59F8440F6aFb16ad86b3bcD6fcBb52bd"
detected_at: "2026-12-26T01:20:00-05:00"
failed_check: "F4"
failed_detail: "buys/sells 84/63=1.33 (need >=2)"
margin_diff: -0.667
margin_diff_pct: -33.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 12.267
max_drawdown_pct: 0.0
chg_30m_pct: 9.904
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 7.728
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4948 FlyTrader

Coin: [[FlyTrader-952b52bd]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 84/63=1.33 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +240% (need +50..+300), 1h +240% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.97 (need >=0.82)
- [[Rule F3]] PASS: liq $43,183 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 84/63=1.33 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.63 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 12.267%, max drawdown 0.0%, 30m change 9.904%, first touch neither, hypothetical exit TIME_30M 7.728% → WIN
