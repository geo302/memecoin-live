---
near_miss: "NM-3887"
symbol: "CookingCat"
contract: "0xb200000000000000000000c02Ac4EfaaC3c5170C"
detected_at: "2026-12-23T10:39:18-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.62 (need >=0.82)"
margin_diff: -0.196
margin_diff_pct: -23.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 274.839
max_drawdown_pct: -8.065
chg_30m_pct: 125.774
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.153
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-3887 CookingCat

Coin: [[CookingCat-b200170c]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.62 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +177% (need +50..+300), 1h +177% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.62 (need >=0.82)
- [[Rule F3]] PASS: liq $26,113 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 38/14=2.71 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.05 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 274.839%, max drawdown -8.065%, 30m change 125.774%, first touch TP, hypothetical exit TP 20.153% → WIN
