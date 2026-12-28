---
near_miss: "NM-3530"
symbol: "Grinch"
contract: "0xDb679cc82d41D75EbCAAd5383B02108936a7B866"
detected_at: "2026-12-22T12:13:51-05:00"
failed_check: "F4"
failed_detail: "buys/sells 67/61=1.10 (need >=2)"
margin_diff: -0.902
margin_diff_pct: -45.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 17.117
max_drawdown_pct: 0.0
chg_30m_pct: 17.117
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 14.798
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3530 Grinch

Coin: [[Grinch-db67b866]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 67/61=1.10 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +162% (need +50..+300), 1h +162% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $35,697 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 67/61=1.10 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.04 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 17.117%, max drawdown 0.0%, 30m change 17.117%, first touch neither, hypothetical exit TIME_30M 14.798% → WIN
