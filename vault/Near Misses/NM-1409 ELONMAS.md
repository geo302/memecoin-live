---
near_miss: "NM-1409"
symbol: "ELONMAS"
contract: "0x4071940Ce012d936B6bD2AC3C2085C1b4F024175"
detected_at: "2026-12-17T09:59:24-05:00"
failed_check: "F4"
failed_detail: "buys/sells 70/43=1.63 (need >=2)"
margin_diff: -0.372
margin_diff_pct: -18.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: 0.0
chg_30m_pct: 0.0
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.98
hypothetical_outcome: "LOSS"
smart_wallet_count: 24
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1409 ELONMAS

Coin: [[ELONMAS-40714175]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 70/43=1.63 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +194% (need +50..+300), 1h +606% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.98 (need >=0.82)
- [[Rule F3]] PASS: liq $25,498 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 70/43=1.63 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.23 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 0.0%, max drawdown 0.0%, 30m change 0.0%, first touch neither, hypothetical exit F6_TIME -1.98% → LOSS
