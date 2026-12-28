---
near_miss: "NM-3170"
symbol: "해치"
contract: "0x751e899D90140ce39977eDD79cfE0F67575E6b90"
detected_at: "2026-12-21T13:44:30-05:00"
failed_check: "F4"
failed_detail: "buys/sells 67/60=1.12 (need >=2)"
margin_diff: -0.883
margin_diff_pct: -44.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 27.904
max_drawdown_pct: -4.467
chg_30m_pct: 27.56
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 25.371
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3170 coin

Coin: [[coin-751e6b90]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 67/60=1.12 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +162% (need +50..+300), 1h +162% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $35,974 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 67/60=1.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.11 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 27.904%, max drawdown -4.467%, 30m change 27.56%, first touch TP, hypothetical exit TP 25.371% → WIN
