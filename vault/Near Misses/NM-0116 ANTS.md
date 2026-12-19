---
near_miss: "NM-0116"
symbol: "ANTS"
contract: "0xc3f9372774FDE454F29D0eD38006A6989D561c04"
detected_at: "2026-12-03T13:12:54-05:00"
failed_check: "F3"
failed_detail: "liq $15,523 (need >=$30,000; filter (c) >=$20,000 FAIL)"
margin_diff: -14477
margin_diff_pct: -48.26
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 954.505
max_drawdown_pct: 0.0
chg_30m_pct: 770.968
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 134.255
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F3", "win"]
---
# Near miss NM-0116 ANTS

Coin: [[ANTS-c3f91c04]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $15,523 (need >=$30,000; filter (c) >=$20,000 FAIL)

## All checks
- [[Rule F1]] PASS: 5m +150% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] FAIL: liq $15,523 (need >=$30,000; filter (c) >=$20,000 FAIL)
- [[Rule F4]] PASS: buys/sells 32/8=4.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.85 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 954.505%, max drawdown 0.0%, 30m change 770.968%, first touch TP, hypothetical exit TP 134.255% → WIN
