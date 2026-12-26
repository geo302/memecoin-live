---
near_miss: "NM-4369"
symbol: "QUADRA"
contract: "0x94725a83207b56228EAFb4788267fA126969056e"
detected_at: "2026-12-24T15:25:36-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.74 (need >=0.82)"
margin_diff: -0.076
margin_diff_pct: -9.27
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 591.915
max_drawdown_pct: -4.948
chg_30m_pct: 585.284
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 37.693
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-4369 QUADRA

Coin: [[QUADRA-9472056e]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.74 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +293% (need +50..+300), 1h +293% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.74 (need >=0.82)
- [[Rule F3]] PASS: liq $29,618 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 34/8=4.25 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 18.24 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 591.915%, max drawdown -4.948%, 30m change 585.284%, first touch TP, hypothetical exit TP 37.693% → WIN
