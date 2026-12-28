---
near_miss: "NM-4083"
symbol: "LEAR"
contract: "0x2d7D72f73b884287Dc20Dd291143d6729A22B1FB"
detected_at: "2026-12-23T23:19:40-05:00"
failed_check: "F4"
failed_detail: "buys/sells 79/51=1.55 (need >=2)"
margin_diff: -0.451
margin_diff_pct: -22.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 135.206
max_drawdown_pct: -5.489
chg_30m_pct: 59.535
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 29.1
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4083 LEAR

Coin: [[LEAR-2d7db1fb]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 79/51=1.55 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +69.79% (need +50..+300), 1h +220% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] PASS: liq $31,618 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 79/51=1.55 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.03 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 135.206%, max drawdown -5.489%, 30m change 59.535%, first touch TP, hypothetical exit TP 29.1% → WIN
