---
near_miss: "NM-4911"
symbol: "RATTLE"
contract: "0xb20000000000000000000030E4233839897f003f"
detected_at: "2026-12-25T23:27:29-05:00"
failed_check: "F4"
failed_detail: "buys/sells 78/43=1.81 (need >=2)"
margin_diff: -0.186
margin_diff_pct: -9.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 102.757
max_drawdown_pct: 0.0
chg_30m_pct: 98.937
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.401
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4911 RATTLE

Coin: [[RATTLE-b200003f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 78/43=1.81 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +69.61% (need +50..+300), 1h +285% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.11 (need >=0.82)
- [[Rule F3]] PASS: liq $45,643 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 78/43=1.81 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.74 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 102.757%, max drawdown 0.0%, 30m change 98.937%, first touch TP, hypothetical exit TP 20.401% → WIN
