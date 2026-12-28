---
near_miss: "NM-5319"
symbol: "POM"
contract: "0x6371878227a1262E4eF09D5d0A1eDA801fBCF9A3"
detected_at: "2026-12-26T22:21:09-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.79 (need >=0.82)"
margin_diff: -0.031
margin_diff_pct: -3.78
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 16.312
max_drawdown_pct: 0.0
chg_30m_pct: 16.312
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 14.008
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-5319 POM

Coin: [[POM-6371f9a3]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.79 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +177% (need +50..+300), 1h +177% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.79 (need >=0.82)
- [[Rule F3]] PASS: liq $39,492 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 88/44=2.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.79 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 16.312%, max drawdown 0.0%, 30m change 16.312%, first touch neither, hypothetical exit TIME_30M 14.008% → WIN
