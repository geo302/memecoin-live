---
near_miss: "NM-0105"
symbol: "INTEGRA"
contract: "0xaC8703c160f0017Df9Fcb3FFcD8ABD2DE5Af70de"
detected_at: "2026-12-02T14:03:21-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.63 (need >=0.82)"
margin_diff: -0.188
margin_diff_pct: -22.93
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 7.836
max_drawdown_pct: -2.047
chg_30m_pct: -2.047
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -3.987
hypothetical_outcome: "LOSS"
smart_wallet_count: 1
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-0105 INTEGRA

Coin: [[INTEGRA-ac8770de]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.63 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +116% (need +50..+150)
- [[Rule F2]] FAIL: vol1h/liq 0.63 (need >=0.82)
- [[Rule F3]] PASS: liq $35,693 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 192/21=9.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 19.63 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 7.836%, max drawdown -2.047%, 30m change -2.047%, first touch neither, hypothetical exit F6_TIME -3.987% → LOSS
