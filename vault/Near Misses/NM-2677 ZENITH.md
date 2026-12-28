---
near_miss: "NM-2677"
symbol: "ZENITH"
contract: "0xB2000000000000000000009ca80fb1dfb61a65Ba"
detected_at: "2026-12-20T07:59:41-05:00"
failed_check: "F4"
failed_detail: "buys/sells 119/78=1.53 (need >=2)"
margin_diff: -0.474
margin_diff_pct: -23.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 10.624
max_drawdown_pct: -0.782
chg_30m_pct: 10.624
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 8.433
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2677 ZENITH

Coin: [[ZENITH-b20065ba]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 119/78=1.53 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +67.77% (need +50..+300), 1h +320% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.09 (need >=0.82)
- [[Rule F3]] PASS: liq $48,160 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 119/78=1.53 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.14 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, hp n/r]

## 30-minute tracking
status done, max gain 10.624%, max drawdown -0.782%, 30m change 10.624%, first touch neither, hypothetical exit F6_TIME 8.433% → WIN
