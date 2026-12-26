---
near_miss: "NM-5064"
symbol: "Freenet"
contract: "0x6652c6c0e2443F6B274ca571501dEfb4B1282857"
detected_at: "2026-12-26T08:14:49-05:00"
failed_check: "F4"
failed_detail: "buys/sells 64/49=1.31 (need >=2)"
margin_diff: -0.694
margin_diff_pct: -34.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 24.439
max_drawdown_pct: 0.0
chg_30m_pct: 13.47
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.975
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-5064 Freenet

Coin: [[Freenet-66522857]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 64/49=1.31 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +163% (need +50..+300), 1h +163% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $38,477 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 64/49=1.31 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.45 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 24.439%, max drawdown 0.0%, 30m change 13.47%, first touch TP, hypothetical exit TP 21.975% → WIN
