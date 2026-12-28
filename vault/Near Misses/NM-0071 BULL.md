---
near_miss: "NM-0071"
symbol: "BULL"
contract: "0x33151997f578637ebFfC56596e9Ada1a60FEC1ED"
detected_at: "2026-11-29T13:19:27-05:00"
failed_check: "F1"
failed_detail: "5m +814% (need +50..+150)"
margin_diff: 664.0
margin_diff_pct: 442.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 162.603
max_drawdown_pct: -4.498
chg_30m_pct: 148.6
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.061
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0071 BULL

Coin: [[BULL-3315c1ed]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +814% (need +50..+150)

## All checks
- [[Rule F1]] FAIL: 5m +814% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 1.12 (need >=0.82)
- [[Rule F3]] PASS: liq $33,581 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 74/29=2.55 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.22 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 162.603%, max drawdown -4.498%, 30m change 148.6%, first touch TP, hypothetical exit TP 19.061% → WIN
