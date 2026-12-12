---
near_miss: "NM-0183"
symbol: "ANTS"
contract: "0x3bC456B57cb11f8a9f41095EfE780a64A3Cea915"
detected_at: "2026-12-06T15:51:55-05:00"
failed_check: "F1"
failed_detail: "5m +13.97% (need +50..+300), 1h +594% (need <= +3500)"
margin_diff: -36.03
margin_diff_pct: -72.06
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 57.632
max_drawdown_pct: -10.818
chg_30m_pct: 8.383
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 24.669
hypothetical_outcome: "WIN"
smart_wallet_count: 13
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0183 ANTS

Coin: [[ANTS-3bc4a915]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +13.97% (need +50..+300), 1h +594% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +13.97% (need +50..+300), 1h +594% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $21,714 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 90/41=2.20 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.79 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 57.632%, max drawdown -10.818%, 30m change 8.383%, first touch TP, hypothetical exit TP 24.669% → WIN
