---
near_miss: "NM-1373"
symbol: "Intismeran"
contract: "0xFcbDBE44773C1fCBeA22830069E114899aC23781"
detected_at: "2026-12-17T07:46:50-05:00"
failed_check: "F4"
failed_detail: "buys/sells 87/72=1.21 (need >=2)"
margin_diff: -0.792
margin_diff_pct: -39.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 19.554
max_drawdown_pct: 0.0
chg_30m_pct: 19.554
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 17.186
hypothetical_outcome: "WIN"
smart_wallet_count: 32
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1373 Intismeran

Coin: [[Intismeran-fcbd3781]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 87/72=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +182% (need +50..+300), 1h +182% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.00 (need >=0.82)
- [[Rule F3]] PASS: liq $36,353 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 87/72=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.41 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 19.554%, max drawdown 0.0%, 30m change 19.554%, first touch neither, hypothetical exit TIME_30M 17.186% → WIN
