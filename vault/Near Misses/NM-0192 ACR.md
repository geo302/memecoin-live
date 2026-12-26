---
near_miss: "NM-0192"
symbol: "ACR"
contract: "0xa8EA335381A622c866d1f0ffc6a3a099eCbB2000"
detected_at: "2026-12-07T08:51:12-05:00"
failed_check: "F1"
failed_detail: "5m +378% (need +50..+300), 1h +572% (need <= +3500)"
margin_diff: 78.0
margin_diff_pct: 26.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 437.609
max_drawdown_pct: 0.0
chg_30m_pct: 311.079
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 23.454
hypothetical_outcome: "WIN"
smart_wallet_count: 34
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0192 ACR

Coin: [[ACR-a8ea2000]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +378% (need +50..+300), 1h +572% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +378% (need +50..+300), 1h +572% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.35 (need >=0.82)
- [[Rule F3]] PASS: liq $21,351 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 66/18=3.67 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 17.68 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 437.609%, max drawdown 0.0%, 30m change 311.079%, first touch TP, hypothetical exit TP 23.454% → WIN
