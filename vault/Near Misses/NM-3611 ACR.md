---
near_miss: "NM-3611"
symbol: "ACR"
contract: "0xF3A82487EF25d704A805B28c3D7396D1014c0a66"
detected_at: "2026-12-22T17:29:36-05:00"
failed_check: "F1"
failed_detail: "5m +495% (need +50..+300), 1h +495% (need <= +3500)"
margin_diff: 195.0
margin_diff_pct: 65.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 165.319
max_drawdown_pct: -6.787
chg_30m_pct: 155.319
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 33.682
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-3611 ACR

Coin: [[ACR-f3a80a66]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +495% (need +50..+300), 1h +495% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +495% (need +50..+300), 1h +495% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.18 (need >=0.82)
- [[Rule F3]] PASS: liq $30,627 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 61/30=2.03 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.25 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 165.319%, max drawdown -6.787%, 30m change 155.319%, first touch TP, hypothetical exit TP 33.682% → WIN
