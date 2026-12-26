---
near_miss: "NM-0085"
symbol: "Baldwiper"
contract: "0xf6BC065ea6BCA032218591e118E6f6e4eb30a1aC"
detected_at: "2026-12-01T09:32:51-05:00"
failed_check: "F1"
failed_detail: "5m +381% (need +50..+150)"
margin_diff: 231.0
margin_diff_pct: 154.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 69.175
max_drawdown_pct: -20.841
chg_30m_pct: -15.184
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.35
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0085 Baldwiper

Coin: [[Baldwiper-f6bca1ac]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +381% (need +50..+150)

## All checks
- [[Rule F1]] FAIL: 5m +381% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $55,763 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 95/39=2.44 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.73 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 69.175%, max drawdown -20.841%, 30m change -15.184%, first touch TP, hypothetical exit TP 20.35% → WIN
