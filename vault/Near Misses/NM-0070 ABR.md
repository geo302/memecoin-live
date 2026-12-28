---
near_miss: "NM-0070"
symbol: "ABR"
contract: "0x5A86327A4459CA3a0975fcd6F88D009B0bfd9b61"
detected_at: "2026-11-29T13:13:07-05:00"
failed_check: "F1"
failed_detail: "5m +600% (need +50..+150)"
margin_diff: 450.0
margin_diff_pct: 300.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 203.4
max_drawdown_pct: -7.366
chg_30m_pct: 158.242
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 26.732
hypothetical_outcome: "WIN"
smart_wallet_count: 35
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0070 ABR

Coin: [[ABR-5a869b61]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +600% (need +50..+150)

## All checks
- [[Rule F1]] FAIL: 5m +600% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 1.17 (need >=0.82)
- [[Rule F3]] PASS: liq $35,665 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 60/21=2.86 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.89 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 203.4%, max drawdown -7.366%, 30m change 158.242%, first touch TP, hypothetical exit TP 26.732% → WIN
