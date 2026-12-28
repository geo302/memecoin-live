---
near_miss: "NM-5272"
symbol: "Cryptokoin"
contract: "0x07e19Ae69fcDa98c9828A45a3f80E26E325a42D0"
detected_at: "2026-12-26T19:27:00-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.36 (need >=0.82)"
margin_diff: -0.457
margin_diff_pct: -55.73
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 17.584
max_drawdown_pct: 0.0
chg_30m_pct: 17.584
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 15.256
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-5272 Cryptokoin

Coin: [[Cryptokoin-07e142d0]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.36 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +105% (need +50..+300), 1h +105% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.36 (need >=0.82)
- [[Rule F3]] PASS: liq $34,021 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 41/17=2.41 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.19 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 17.584%, max drawdown 0.0%, 30m change 17.584%, first touch neither, hypothetical exit TIME_30M 15.256% → WIN
