---
near_miss: "NM-2507"
symbol: "INSTAR"
contract: "0x27eB2d0c2da4Fc5c72eB7cC2e30096Df44271483"
detected_at: "2026-12-19T22:35:28-05:00"
failed_check: "F4"
failed_detail: "buys/sells 118/88=1.34 (need >=2)"
margin_diff: -0.659
margin_diff_pct: -32.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 24.797
max_drawdown_pct: 0.0
chg_30m_pct: 24.797
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.326
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2507 INSTAR

Coin: [[INSTAR-27eb1483]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 118/88=1.34 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +166% (need +50..+300), 1h +809% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.81 (need >=0.82)
- [[Rule F3]] PASS: liq $30,526 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 118/88=1.34 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.49 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 24.797%, max drawdown 0.0%, 30m change 24.797%, first touch TP, hypothetical exit TP 22.326% → WIN
