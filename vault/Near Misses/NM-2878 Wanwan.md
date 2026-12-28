---
near_miss: "NM-2878"
symbol: "Wanwan"
contract: "0xC54dbc1fc192c3d33f9F1c6431D66eb0231A851A"
detected_at: "2026-12-20T17:25:30-05:00"
failed_check: "F4"
failed_detail: "buys/sells 80/73=1.10 (need >=2)"
margin_diff: -0.904
margin_diff_pct: -45.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 15.088
max_drawdown_pct: 0.0
chg_30m_pct: 15.088
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 12.809
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2878 Wanwan

Coin: [[Wanwan-c54d851a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 80/73=1.10 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +174% (need +50..+300), 1h +174% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $38,269 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 80/73=1.10 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.14 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 15.088%, max drawdown 0.0%, 30m change 15.088%, first touch neither, hypothetical exit TIME_30M 12.809% → WIN
