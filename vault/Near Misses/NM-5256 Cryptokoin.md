---
near_miss: "NM-5256"
symbol: "Cryptokoin"
contract: "0x4AE25B697745f50863810Bc64a7B69Dcc8E6A6BA"
detected_at: "2026-12-26T18:52:46-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.50 (need >=0.82)"
margin_diff: -0.324
margin_diff_pct: -39.51
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 60.733
max_drawdown_pct: 0.0
chg_30m_pct: 51.608
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 57.55
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-5256 Cryptokoin

Coin: [[Cryptokoin-4ae2a6ba]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.50 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +126% (need +50..+300), 1h +126% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.50 (need >=0.82)
- [[Rule F3]] PASS: liq $35,609 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 58/28=2.07 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.64 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 60.733%, max drawdown 0.0%, 30m change 51.608%, first touch TP, hypothetical exit TP 57.55% → WIN
