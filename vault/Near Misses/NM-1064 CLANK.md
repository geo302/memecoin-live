---
near_miss: "NM-1064"
symbol: "CLANK"
contract: "0x9B2Aa19839c38C442EDA11E58B31088F6F2fb5A9"
detected_at: "2026-12-16T09:02:59-05:00"
failed_check: "F1"
failed_detail: "5m +449% (need +50..+300), 1h +449% (need <= +3500)"
margin_diff: 149.0
margin_diff_pct: 49.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 155.19
max_drawdown_pct: -7.784
chg_30m_pct: 87.558
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.215
hypothetical_outcome: "WIN"
smart_wallet_count: 23
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-1064 CLANK

Coin: [[CLANK-9b2ab5a9]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +449% (need +50..+300), 1h +449% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +449% (need +50..+300), 1h +449% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $20,199 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 54/21=2.57 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.08 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 155.19%, max drawdown -7.784%, 30m change 87.558%, first touch TP, hypothetical exit TP 22.215% → WIN
