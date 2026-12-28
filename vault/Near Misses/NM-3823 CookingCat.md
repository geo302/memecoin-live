---
near_miss: "NM-3823"
symbol: "CookingCat"
contract: "0xb2000000000000000000007FCd47d5121f0Bf7da"
detected_at: "2026-12-23T06:46:26-05:00"
failed_check: "F4"
failed_detail: "buys/sells 366/222=1.65 (need >=2)"
margin_diff: -0.351
margin_diff_pct: -17.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 29.187
max_drawdown_pct: -7.048
chg_30m_pct: -3.4
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.33
hypothetical_outcome: "WIN"
smart_wallet_count: 80
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3823 CookingCat

Coin: [[CookingCat-b200f7da]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 366/222=1.65 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +51.28% (need +50..+300), 1h +100% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.17 (need >=0.82)
- [[Rule F3]] PASS: liq $105,852 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 366/222=1.65 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.47 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, hp n/r]

## 30-minute tracking
status done, max gain 29.187%, max drawdown -7.048%, 30m change -3.4%, first touch TP, hypothetical exit TP 20.33% → WIN
