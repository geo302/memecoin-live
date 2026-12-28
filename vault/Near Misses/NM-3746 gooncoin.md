---
near_miss: "NM-3746"
symbol: "gooncoin"
contract: "0xB86E4346398582d3B1aa15dBDCBb8b1D92C35C5d"
detected_at: "2026-12-23T01:48:53-05:00"
failed_check: "F1"
failed_detail: "5m +12.51% (need +50..+300), 1h +196% (need <= +3500)"
margin_diff: -37.49
margin_diff_pct: -74.98
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 44.339
max_drawdown_pct: 0.0
chg_30m_pct: 43.964
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.286
hypothetical_outcome: "WIN"
smart_wallet_count: 33
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-3746 gooncoin

Coin: [[gooncoin-b86e5c5d]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +12.51% (need +50..+300), 1h +196% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +12.51% (need +50..+300), 1h +196% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $40,415 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 127/61=2.08 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.12 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, hp n/r]

## 30-minute tracking
status done, max gain 44.339%, max drawdown 0.0%, 30m change 43.964%, first touch TP, hypothetical exit TP 19.286% → WIN
