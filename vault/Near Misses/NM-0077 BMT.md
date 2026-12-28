---
near_miss: "NM-0077"
symbol: "BMT"
contract: "0x86ddf6a9b5e2c06CC3b6Fec33DFBb863508Fe287"
detected_at: "2026-11-30T12:51:35-05:00"
failed_check: "F1"
failed_detail: "5m +1087% (need +50..+150)"
margin_diff: 937.0
margin_diff_pct: 624.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 65.513
max_drawdown_pct: 0.0
chg_30m_pct: 44.231
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.532
hypothetical_outcome: "WIN"
smart_wallet_count: 15
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0077 BMT

Coin: [[BMT-86dde287]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +1087% (need +50..+150)

## All checks
- [[Rule F1]] FAIL: 5m +1087% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $38,707 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 72/30=2.40 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.75 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 65.513%, max drawdown 0.0%, 30m change 44.231%, first touch TP, hypothetical exit TP 21.532% → WIN
