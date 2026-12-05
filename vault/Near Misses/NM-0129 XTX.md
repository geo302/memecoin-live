---
near_miss: "NM-0129"
symbol: "XTX"
contract: "0xb200000000000000000000a438F3CF41b538EA7f"
detected_at: "2026-12-04T08:05:02-05:00"
failed_check: "F1"
failed_detail: "5m +323% (need +50..+150)"
margin_diff: 173.0
margin_diff_pct: 115.33
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 57.406
max_drawdown_pct: 0.0
chg_30m_pct: 57.406
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 44.571
hypothetical_outcome: "WIN"
smart_wallet_count: 18
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0129 XTX

Coin: [[XTX-b200ea7f]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +323% (need +50..+150)

## All checks
- [[Rule F1]] FAIL: 5m +323% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $49,113 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 80/31=2.58 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.03 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 57.406%, max drawdown 0.0%, 30m change 57.406%, first touch TP, hypothetical exit TP 44.571% → WIN
