---
near_miss: "NM-2592"
symbol: "RENTR"
contract: "0xb20000000000000000000090E6476c35c0cAf77b"
detected_at: "2026-12-20T03:08:40-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.36 (need >=0.82)"
margin_diff: -0.456
margin_diff_pct: -55.61
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 174.142
max_drawdown_pct: 0.0
chg_30m_pct: 132.567
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 24.657
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-2592 RENTR

Coin: [[RENTR-b200f77b]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.36 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +110% (need +50..+300), 1h +110% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.36 (need >=0.82)
- [[Rule F3]] PASS: liq $29,517 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 28/13=2.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.67 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 174.142%, max drawdown 0.0%, 30m change 132.567%, first touch TP, hypothetical exit TP 24.657% → WIN
