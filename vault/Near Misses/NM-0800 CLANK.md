---
near_miss: "NM-0800"
symbol: "CLANK"
contract: "0xB200000000000000000000119681709809E8799D"
detected_at: "2026-12-15T11:27:13-05:00"
failed_check: "F1"
failed_detail: "5m +311% (need +50..+300), 1h +311% (need <= +3500)"
margin_diff: 11.0
margin_diff_pct: 3.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 356.75
max_drawdown_pct: 0.0
chg_30m_pct: 297.529
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 37.031
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0800 CLANK

Coin: [[CLANK-b200799d]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +311% (need +50..+300), 1h +311% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +311% (need +50..+300), 1h +311% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.25 (need >=0.82)
- [[Rule F3]] PASS: liq $31,892 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 78/32=2.44 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.12 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 356.75%, max drawdown 0.0%, 30m change 297.529%, first touch TP, hypothetical exit TP 37.031% → WIN
