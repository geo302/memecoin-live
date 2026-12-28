---
near_miss: "NM-4950"
symbol: "FlyTrader"
contract: "0x69287AA6fCe700c9FB1Fcd430cC5f61786C98C9b"
detected_at: "2026-12-26T01:23:18-05:00"
failed_check: "F4"
failed_detail: "buys/sells 70/53=1.32 (need >=2)"
margin_diff: -0.679
margin_diff_pct: -33.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 57.806
max_drawdown_pct: 0.0
chg_30m_pct: 57.806
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 27.995
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4950 FlyTrader

Coin: [[FlyTrader-69288c9b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 70/53=1.32 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +165% (need +50..+300), 1h +165% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.98 (need >=0.82)
- [[Rule F3]] PASS: liq $38,133 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 70/53=1.32 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.62 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 57.806%, max drawdown 0.0%, 30m change 57.806%, first touch TP, hypothetical exit TP 27.995% → WIN
