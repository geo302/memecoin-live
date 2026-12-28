---
near_miss: "NM-1996"
symbol: "SONIA"
contract: "0x12FbF8c673ea56b7146b4661bb1d8f59b0B169A1"
detected_at: "2026-12-18T21:35:12-05:00"
failed_check: "F4"
failed_detail: "buys/sells 68/58=1.17 (need >=2)"
margin_diff: -0.828
margin_diff_pct: -41.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 44.394
max_drawdown_pct: 0.0
chg_30m_pct: 44.394
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 27.227
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1996 SONIA

Coin: [[SONIA-12fb69a1]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 68/58=1.17 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +126% (need +50..+300), 1h +126% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $35,363 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 68/58=1.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.23 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 44.394%, max drawdown 0.0%, 30m change 44.394%, first touch TP, hypothetical exit TP 27.227% → WIN
