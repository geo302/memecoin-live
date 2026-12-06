---
near_miss: "NM-0147"
symbol: "HOPE"
contract: "0xb8944F95aB41c51a92021B1FC0254eB4F372ABCf"
detected_at: "2026-12-05T12:59:54-05:00"
failed_check: "F3"
failed_detail: "liq $24,950 (need >=$30,000; filter (c) >=$20,000 ok)"
margin_diff: -5050
margin_diff_pct: -16.83
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 79.901
max_drawdown_pct: -19.087
chg_30m_pct: 33.067
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 30.732
hypothetical_outcome: "WIN"
smart_wallet_count: 49
tags: ["near-miss", "failed/F3", "win"]
---
# Near miss NM-0147 HOPE

Coin: [[HOPE-b894abcf]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $24,950 (need >=$30,000; filter (c) >=$20,000 ok)

## All checks
- [[Rule F1]] PASS: 5m +130% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 1.36 (need >=0.82)
- [[Rule F3]] FAIL: liq $24,950 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 86/43=2.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.36 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 79.901%, max drawdown -19.087%, 30m change 33.067%, first touch TP, hypothetical exit TP 30.732% → WIN
