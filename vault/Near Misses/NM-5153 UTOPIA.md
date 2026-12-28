---
near_miss: "NM-5153"
symbol: "UTOPIA"
contract: "0x2b83083B633A92191CC86973Eb4eAb7E977E5679"
detected_at: "2026-12-26T13:34:19-05:00"
failed_check: "F1"
failed_detail: "5m +328% (need +50..+300), 1h +328% (need <= +3500)"
margin_diff: 28.0
margin_diff_pct: 9.33
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 39.511
max_drawdown_pct: 0.0
chg_30m_pct: 39.511
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 31.707
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-5153 UTOPIA

Coin: [[UTOPIA-2b835679]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +328% (need +50..+300), 1h +328% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +328% (need +50..+300), 1h +328% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.32 (need >=0.82)
- [[Rule F3]] PASS: liq $21,368 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 87/40=2.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.67 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 39.511%, max drawdown 0.0%, 30m change 39.511%, first touch TP, hypothetical exit TP 31.707% → WIN
