---
near_miss: "NM-3903"
symbol: "AIGO"
contract: "0xb20000000000000000000029F1AA763856Af2300"
detected_at: "2026-12-23T11:57:26-05:00"
failed_check: "F4"
failed_detail: "buys/sells 330/268=1.23 (need >=2)"
margin_diff: -0.769
margin_diff_pct: -38.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 5.779
max_drawdown_pct: -76.401
chg_30m_pct: -76.401
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 2.148
hypothetical_outcome: "WIN"
smart_wallet_count: 80
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3903 AIGO

Coin: [[AIGO-b2002300]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 330/268=1.23 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +51.4% (need +50..+300), 1h +112% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.03 (need >=0.82)
- [[Rule F3]] PASS: liq $95,841 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 330/268=1.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.49 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, hp n/r]

## 30-minute tracking
status done, max gain 5.779%, max drawdown -76.401%, 30m change -76.401%, first touch SL, hypothetical exit F6_TIME 2.148% → WIN
