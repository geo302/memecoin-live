---
near_miss: "NM-5251"
symbol: "Cryptokoin"
contract: "0x2763d1615Cb0B52f6eE1654F3e38EbD9CC2cFeD8"
detected_at: "2026-12-26T18:35:33-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.69 (need >=0.82)"
margin_diff: -0.131
margin_diff_pct: -15.98
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 61.253
max_drawdown_pct: 0.0
chg_30m_pct: 61.253
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 26.224
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-5251 Cryptokoin

Coin: [[Cryptokoin-2763fed8]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.69 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +150% (need +50..+300), 1h +150% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.69 (need >=0.82)
- [[Rule F3]] PASS: liq $37,534 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 85/42=2.02 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.74 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 61.253%, max drawdown 0.0%, 30m change 61.253%, first touch TP, hypothetical exit TP 26.224% → WIN
