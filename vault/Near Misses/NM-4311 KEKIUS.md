---
near_miss: "NM-4311"
symbol: "KEKIUS"
contract: "0xd2238084DB30Aed721eca79d1393AfB58fcB0306"
detected_at: "2026-12-24T11:57:31-05:00"
failed_check: "F4"
failed_detail: "buys/sells 69/57=1.21 (need >=2)"
margin_diff: -0.789
margin_diff_pct: -39.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 5.714
max_drawdown_pct: 0.0
chg_30m_pct: 5.714
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 3.621
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4311 KEKIUS

Coin: [[KEKIUS-d2230306]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 69/57=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +247% (need +50..+300), 1h +247% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.82 (need >=0.82)
- [[Rule F3]] PASS: liq $44,328 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 69/57=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.24 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 5.714%, max drawdown 0.0%, 30m change 5.714%, first touch neither, hypothetical exit F6_TIME 3.621% → WIN
