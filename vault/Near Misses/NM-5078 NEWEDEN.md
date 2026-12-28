---
near_miss: "NM-5078"
symbol: "NEWEDEN"
contract: "0xb2000000000000000000005B67B53136AE75c8A1"
detected_at: "2026-12-26T09:15:33-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.28 (need >=0.82)"
margin_diff: -0.537
margin_diff_pct: -65.49
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 4.773
max_drawdown_pct: 0.0
chg_30m_pct: 4.773
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 2.698
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-5078 NEWEDEN

Coin: [[NEWEDEN-b200c8a1]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.28 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +146% (need +50..+300), 1h +146% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.28 (need >=0.82)
- [[Rule F3]] PASS: liq $33,682 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 27/4=6.75 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 19.28 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 4.773%, max drawdown 0.0%, 30m change 4.773%, first touch neither, hypothetical exit F6_TIME 2.698% → WIN
