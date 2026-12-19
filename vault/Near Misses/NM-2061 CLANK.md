---
near_miss: "NM-2061"
symbol: "CLANK"
contract: "0x373017015Ac1D98489d2C2910B169533A525F18E"
detected_at: "2026-12-19T00:46:23-05:00"
failed_check: "F1"
failed_detail: "5m +440% (need +50..+300), 1h +440% (need <= +3500)"
margin_diff: 140.0
margin_diff_pct: 46.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 308.969
max_drawdown_pct: 0.0
chg_30m_pct: 159.192
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 23.172
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-2061 CLANK

Coin: [[CLANK-3730f18e]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +440% (need +50..+300), 1h +440% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +440% (need +50..+300), 1h +440% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $22,826 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 49/21=2.33 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.52 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 308.969%, max drawdown 0.0%, 30m change 159.192%, first touch TP, hypothetical exit TP 23.172% → WIN
