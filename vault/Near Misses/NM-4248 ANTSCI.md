---
near_miss: "NM-4248"
symbol: "ANTSCI"
contract: "0xb200000000000000000000Fb85B4A702bd5f06eE"
detected_at: "2026-12-24T08:06:45-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.32 (need >=0.82)"
margin_diff: -0.503
margin_diff_pct: -61.34
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 98.751
max_drawdown_pct: -16.015
chg_30m_pct: -16.015
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 30.923
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-4248 ANTSCI

Coin: [[ANTSCI-b20006ee]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.32 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +231% (need +50..+300), 1h +231% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.32 (need >=0.82)
- [[Rule F3]] PASS: liq $25,110 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 27/4=6.75 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 19.32 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 98.751%, max drawdown -16.015%, 30m change -16.015%, first touch TP, hypothetical exit TP 30.923% → WIN
