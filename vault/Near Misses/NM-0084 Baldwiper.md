---
near_miss: "NM-0084"
symbol: "Baldwiper"
contract: "0x93369446Ae053ECc855A0db445bb3F99341bF901"
detected_at: "2026-12-01T09:30:38-05:00"
failed_check: "F1"
failed_detail: "5m +739% (need +50..+150)"
margin_diff: 589.0
margin_diff_pct: 392.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 109.433
max_drawdown_pct: -12.386
chg_30m_pct: 41.233
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 23.709
hypothetical_outcome: "WIN"
smart_wallet_count: 7
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0084 Baldwiper

Coin: [[Baldwiper-9336f901]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +739% (need +50..+150)

## All checks
- [[Rule F1]] FAIL: 5m +739% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 0.90 (need >=0.82)
- [[Rule F3]] PASS: liq $40,707 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 85/36=2.36 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.62 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 109.433%, max drawdown -12.386%, 30m change 41.233%, first touch TP, hypothetical exit TP 23.709% → WIN
