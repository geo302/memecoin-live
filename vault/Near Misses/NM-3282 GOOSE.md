---
near_miss: "NM-3282"
symbol: "GOOSE"
contract: "0x10706199B0589567B1732Ec439b8320987c42054"
detected_at: "2026-12-21T21:34:51-05:00"
failed_check: "F1"
failed_detail: "5m +416% (need +50..+300), 1h +416% (need <= +3500)"
margin_diff: 116.0
margin_diff_pct: 38.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 340.902
max_drawdown_pct: 0.0
chg_30m_pct: 238.258
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 33.869
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-3282 GOOSE

Coin: [[GOOSE-10702054]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +416% (need +50..+300), 1h +416% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +416% (need +50..+300), 1h +416% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.08 (need >=0.82)
- [[Rule F3]] PASS: liq $26,691 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 58/26=2.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.54 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 340.902%, max drawdown 0.0%, 30m change 238.258%, first touch TP, hypothetical exit TP 33.869% → WIN
