---
near_miss: "NM-3917"
symbol: "AZL"
contract: "0xB2000000000000000000004f8BD8E978643c35F2"
detected_at: "2026-12-23T12:48:15-05:00"
failed_check: "WP"
failed_detail: "winner_pattern unmet: 1h +82.13% < +100%"
margin_diff: null
margin_diff_pct: null
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 766.376
max_drawdown_pct: 0.0
chg_30m_pct: 598.257
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.3
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/WP", "win"]
---
# Near miss NM-3917 AZL

Coin: [[AZL-b20035f2]]  ·  Failed only: [[Rule WP]]  ·  [[Near Misses]]

Never traded. Failed **WP**: winner_pattern unmet: 1h +82.13% < +100%

## All checks
- [[Rule F1]] PASS: 5m +58.22% (need +50..+300), 1h +82.13% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $25,708 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 58/26=2.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.3 (need >=12)
- [[Rule WP]] FAIL: winner_pattern unmet: 1h +82.13% < +100%
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 766.376%, max drawdown 0.0%, 30m change 598.257%, first touch TP, hypothetical exit TP 20.3% → WIN
