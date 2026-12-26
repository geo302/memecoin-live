---
near_miss: "NM-2057"
symbol: "aeon"
contract: "0xAec9D3b0E7E0C1479537A46EA18A3BFD1DC3B1F8"
detected_at: "2026-12-19T00:37:19-05:00"
failed_check: "F1"
failed_detail: "5m +22.79% (need +50..+300), 1h +380% (need <= +3500)"
margin_diff: -27.21
margin_diff_pct: -54.42
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 19.068
max_drawdown_pct: 0.0
chg_30m_pct: 19.068
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 16.711
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-2057 aeon

Coin: [[aeon-aec9b1f8]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +22.79% (need +50..+300), 1h +380% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +22.79% (need +50..+300), 1h +380% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] PASS: liq $21,047 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 78/37=2.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.14 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 19.068%, max drawdown 0.0%, 30m change 19.068%, first touch neither, hypothetical exit TIME_30M 16.711% → WIN
