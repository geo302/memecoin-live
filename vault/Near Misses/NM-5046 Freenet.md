---
near_miss: "NM-5046"
symbol: "Freenet"
contract: "0xa58414Db13138b234f65abd609A4BAcdf5a55B0c"
detected_at: "2026-12-26T06:57:23-05:00"
failed_check: "F4"
failed_detail: "buys/sells 93/65=1.43 (need >=2)"
margin_diff: -0.569
margin_diff_pct: -28.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 7.391
max_drawdown_pct: 0.0
chg_30m_pct: 7.391
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 5.264
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-5046 Freenet

Coin: [[Freenet-a5845b0c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 93/65=1.43 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +241% (need +50..+300), 1h +241% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.13 (need >=0.82)
- [[Rule F3]] PASS: liq $43,687 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 93/65=1.43 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.99 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 7.391%, max drawdown 0.0%, 30m change 7.391%, first touch neither, hypothetical exit F6_TIME 5.264% → WIN
