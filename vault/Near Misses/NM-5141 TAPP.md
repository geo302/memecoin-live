---
near_miss: "NM-5141"
symbol: "TAPP"
contract: "0x5159a8f8d13e146b4cda1c2742493155a2ff9bcf"
detected_at: "2026-12-26T12:56:05-05:00"
failed_check: "F3"
failed_detail: "liq $15,040 (need >=$20,000; filter (c) >=$20,000 FAIL)"
margin_diff: -4960
margin_diff_pct: -24.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 64.292
max_drawdown_pct: 0.0
chg_30m_pct: 64.292
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 61.039
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F3", "win"]
---
# Near miss NM-5141 TAPP

Coin: [[TAPP-51599bcf]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $15,040 (need >=$20,000; filter (c) >=$20,000 FAIL)

## All checks
- [[Rule F1]] PASS: 5m +134.36% (need +50..+300), 1h +134.36% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] FAIL: liq $15,040 (need >=$20,000; filter (c) >=$20,000 FAIL)
- [[Rule F4]] PASS: buys/sells 42/16=2.62 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.09 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 64.292%, max drawdown 0.0%, 30m change 64.292%, first touch TP, hypothetical exit TP 61.039% → WIN
