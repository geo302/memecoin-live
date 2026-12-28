---
near_miss: "NM-1652"
symbol: "NETWORK"
contract: "0x26654268CD9EaBB9E9120889bB615f0129FbB8d4"
detected_at: "2026-12-18T01:49:45-05:00"
failed_check: "F4"
failed_detail: "buys/sells 73/58=1.26 (need >=2)"
margin_diff: -0.741
margin_diff_pct: -37.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 29.776
max_drawdown_pct: 0.0
chg_30m_pct: 29.776
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 27.207
hypothetical_outcome: "WIN"
smart_wallet_count: 15
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1652 NETWORK

Coin: [[NETWORK-2665b8d4]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 73/58=1.26 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +158% (need +50..+300), 1h +158% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] PASS: liq $34,538 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 73/58=1.26 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.45 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 29.776%, max drawdown 0.0%, 30m change 29.776%, first touch TP, hypothetical exit TP 27.207% → WIN
