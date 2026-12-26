---
near_miss: "NM-3609"
symbol: "KISHU"
contract: "0x5b9cb0Bcf1e7F9cFB11135d427cF37cfD438314D"
detected_at: "2026-12-22T17:23:59-05:00"
failed_check: "F4"
failed_detail: "buys/sells 88/68=1.29 (need >=2)"
margin_diff: -0.706
margin_diff_pct: -35.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 26.361
max_drawdown_pct: 0.0
chg_30m_pct: 26.361
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.006
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3609 KISHU

Coin: [[KISHU-5b9c314d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 88/68=1.29 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +214% (need +50..+300), 1h +214% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.11 (need >=0.82)
- [[Rule F3]] PASS: liq $41,892 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 88/68=1.29 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.69 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 26.361%, max drawdown 0.0%, 30m change 26.361%, first touch TP, hypothetical exit TP 21.006% → WIN
