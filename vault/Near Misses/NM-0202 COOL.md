---
near_miss: "NM-0202"
symbol: "COOL"
contract: "0xB20000000000000000000037579F610A3a908e01"
detected_at: "2026-12-07T15:51:19-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.61 (need >=0.82)"
margin_diff: -0.21
margin_diff_pct: -25.61
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 26.712
max_drawdown_pct: -91.985
chg_30m_pct: -91.985
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.382
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0202 COOL

Coin: [[COOL-b2008e01]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.61 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +76.31% (need +50..+300), 1h +798% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.61 (need >=0.82)
- [[Rule F3]] PASS: liq $24,568 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 146/6=24.33 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 19.61 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 26.712%, max drawdown -91.985%, 30m change -91.985%, first touch TP, hypothetical exit TP 20.382% → WIN
