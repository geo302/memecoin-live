---
near_miss: "NM-0113"
symbol: "DTCCT"
contract: "0x0886eF0973e542a7176dAd63De56c91006Af4D1c"
detected_at: "2026-12-03T12:23:52-05:00"
failed_check: "F1"
failed_detail: "5m +724% (need +50..+150)"
margin_diff: 574.0
margin_diff_pct: 382.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 176.912
max_drawdown_pct: -20.083
chg_30m_pct: 168.27
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.461
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0113 DTCCT

Coin: [[DTCCT-08864d1c]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +724% (need +50..+150)

## All checks
- [[Rule F1]] FAIL: 5m +724% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $30,610 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 69/24=2.88 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.58 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 176.912%, max drawdown -20.083%, 30m change 168.27%, first touch TP, hypothetical exit TP 21.461% → WIN
