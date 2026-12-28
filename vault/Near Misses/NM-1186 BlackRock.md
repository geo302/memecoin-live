---
near_miss: "NM-1186"
symbol: "BlackRock"
contract: "0xb2000000000000000000009F32C09fE0b14f8102"
detected_at: "2026-12-16T18:46:30-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.38 (need >=0.82)"
margin_diff: -0.444
margin_diff_pct: -54.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 192.837
max_drawdown_pct: 0.0
chg_30m_pct: 176.575
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 26.886
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-1186 BlackRock

Coin: [[BlackRock-b2008102]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.38 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +140% (need +50..+300), 1h +140% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.38 (need >=0.82)
- [[Rule F3]] PASS: liq $28,450 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 27/8=3.38 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 16.13 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 192.837%, max drawdown 0.0%, 30m change 176.575%, first touch TP, hypothetical exit TP 26.886% → WIN
