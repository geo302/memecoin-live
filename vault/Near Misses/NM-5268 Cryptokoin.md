---
near_miss: "NM-5268"
symbol: "Cryptokoin"
contract: "0x83B8415b79d554d264439DfA18Ef11fA5E525bbA"
detected_at: "2026-12-26T19:19:43-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.50 (need >=0.82)"
margin_diff: -0.323
margin_diff_pct: -39.39
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 37.5
max_drawdown_pct: 0.0
chg_30m_pct: 35.903
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 27.494
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-5268 Cryptokoin

Coin: [[Cryptokoin-83b85bba]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.50 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +143% (need +50..+300), 1h +143% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.50 (need >=0.82)
- [[Rule F3]] PASS: liq $37,032 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 60/27=2.22 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.94 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 37.5%, max drawdown 0.0%, 30m change 35.903%, first touch TP, hypothetical exit TP 27.494% → WIN
