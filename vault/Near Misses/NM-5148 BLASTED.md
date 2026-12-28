---
near_miss: "NM-5148"
symbol: "BLASTED"
contract: "0xd76250ce18e1e1A06F687e3fe9EB8e016Dde9589"
detected_at: "2026-12-26T13:19:32-05:00"
failed_check: "F4"
failed_detail: "buys/sells 86/46=1.87 (need >=2)"
margin_diff: -0.13
margin_diff_pct: -6.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 38.257
max_drawdown_pct: 0.0
chg_30m_pct: 34.352
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 35.519
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-5148 BLASTED

Coin: [[BLASTED-d7629589]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 86/46=1.87 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +197% (need +50..+300), 1h +197% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $41,031 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 86/46=1.87 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.61 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 38.257%, max drawdown 0.0%, 30m change 34.352%, first touch TP, hypothetical exit TP 35.519% → WIN
