---
near_miss: "NM-3594"
symbol: "SCAT"
contract: "0x208481941Ac1014803a533AC7388caAe15EfD9F3"
detected_at: "2026-12-22T16:35:30-05:00"
failed_check: "F4"
failed_detail: "buys/sells 57/50=1.14 (need >=2)"
margin_diff: -0.86
margin_diff_pct: -43.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 23.717
max_drawdown_pct: 0.0
chg_30m_pct: 18.29
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.268
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3594 SCAT

Coin: [[SCAT-2084d9f3]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 57/50=1.14 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +121% (need +50..+300), 1h +121% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.96 (need >=0.82)
- [[Rule F3]] PASS: liq $35,303 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 57/50=1.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.24 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 23.717%, max drawdown 0.0%, 30m change 18.29%, first touch TP, hypothetical exit TP 21.268% → WIN
