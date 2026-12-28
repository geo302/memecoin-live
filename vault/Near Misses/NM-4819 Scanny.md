---
near_miss: "NM-4819"
symbol: "Scanny"
contract: "0x927cEA4c4E99140F9a8504e613A725F077f5Cd8D"
detected_at: "2026-12-25T19:06:33-05:00"
failed_check: "F4"
failed_detail: "buys/sells 73/52=1.40 (need >=2)"
margin_diff: -0.596
margin_diff_pct: -29.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 7.429
max_drawdown_pct: -1.403
chg_30m_pct: 7.429
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 5.301
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4819 Scanny

Coin: [[Scanny-927ccd8d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 73/52=1.40 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +223% (need +50..+300), 1h +223% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $42,858 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 73/52=1.40 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.73 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 7.429%, max drawdown -1.403%, 30m change 7.429%, first touch neither, hypothetical exit F6_TIME 5.301% → WIN
