---
near_miss: "NM-5262"
symbol: "Cryptokoin"
contract: "0xb70c8A747E244E2faBDcbfDF657Db43e7a719e5F"
detected_at: "2026-12-26T19:08:37-05:00"
failed_check: "F3"
failed_detail: "liq $16,721 (need >=$20,000; filter (c) >=$20,000 FAIL)"
margin_diff: -3279
margin_diff_pct: -16.39
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 142.809
max_drawdown_pct: -4.53
chg_30m_pct: 142.809
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 67.555
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F3", "win"]
---
# Near miss NM-5262 Cryptokoin

Coin: [[Cryptokoin-b70c9e5f]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $16,721 (need >=$20,000; filter (c) >=$20,000 FAIL)

## All checks
- [[Rule F1]] PASS: 5m +165% (need +50..+300), 1h +165% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] FAIL: liq $16,721 (need >=$20,000; filter (c) >=$20,000 FAIL)
- [[Rule F4]] PASS: buys/sells 50/17=2.94 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.77 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 142.809%, max drawdown -4.53%, 30m change 142.809%, first touch TP, hypothetical exit TP 67.555% → WIN
