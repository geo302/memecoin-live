---
near_miss: "NM-0788"
symbol: "PRED"
contract: "0x2805310754EF3dD30F9C858247992371489951F3"
detected_at: "2026-12-15T10:33:56-05:00"
failed_check: "F1"
failed_detail: "5m +587% (need +50..+300), 1h +587% (need <= +3500)"
margin_diff: 287.0
margin_diff_pct: 95.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 232.632
max_drawdown_pct: 0.0
chg_30m_pct: 213.216
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 55.456
hypothetical_outcome: "WIN"
smart_wallet_count: 19
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0788 PRED

Coin: [[PRED-280551f3]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +587% (need +50..+300), 1h +587% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +587% (need +50..+300), 1h +587% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.27 (need >=0.82)
- [[Rule F3]] PASS: liq $26,364 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 87/40=2.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.62 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 232.632%, max drawdown 0.0%, 30m change 213.216%, first touch TP, hypothetical exit TP 55.456% → WIN
