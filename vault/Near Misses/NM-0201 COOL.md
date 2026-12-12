---
near_miss: "NM-0201"
symbol: "COOL"
contract: "0x3EA519eA86E4aB41D0E4dC4d6FFBccEdD8426E23"
detected_at: "2026-12-07T15:43:23-05:00"
failed_check: "F4"
failed_detail: "buys/sells 103/59=1.75 (need >=2)"
margin_diff: -0.254
margin_diff_pct: -12.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 84.513
max_drawdown_pct: -3.478
chg_30m_pct: 12.418
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 18.915
hypothetical_outcome: "WIN"
smart_wallet_count: 28
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0201 COOL

Coin: [[COOL-3ea56e23]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 103/59=1.75 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +216% (need +50..+300), 1h +860% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $26,510 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 103/59=1.75 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.44 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, hp n/r]

## 30-minute tracking
status done, max gain 84.513%, max drawdown -3.478%, 30m change 12.418%, first touch TP, hypothetical exit TP 18.915% → WIN
