---
near_miss: "NM-5341"
symbol: "PERQ"
contract: "0x50622D15CC2E887059dD0b43941806AeB974d93e"
detected_at: "2026-12-26T23:36:29-05:00"
failed_check: "F1"
failed_detail: "5m +431% (need +50..+300), 1h +431% (need <= +3500)"
margin_diff: 131.0
margin_diff_pct: 43.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.261
max_drawdown_pct: 0.0
chg_30m_pct: 0.261
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.725
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-5341 PERQ

Coin: [[PERQ-5062d93e]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +431% (need +50..+300), 1h +431% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +431% (need +50..+300), 1h +431% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.02 (need >=0.82)
- [[Rule F3]] PASS: liq $23,604 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 82/38=2.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.33 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 0.261%, max drawdown 0.0%, 30m change 0.261%, first touch neither, hypothetical exit F6_TIME -1.725% → LOSS
