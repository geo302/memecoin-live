---
near_miss: "NM-3123"
symbol: "QUANT"
contract: "0x3701DD25b712061aD7A5395ECAE4C31cc482D7dF"
detected_at: "2026-12-21T10:56:30-05:00"
failed_check: "F1"
failed_detail: "5m +4060% (need +50..+300), 1h +4060% (need <= +3500)"
margin_diff: 3760.0
margin_diff_pct: 1253.33
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -100.0
chg_30m_pct: -100.0
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -37.379
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-3123 QUANT

Coin: [[QUANT-3701d7df]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +4060% (need +50..+300), 1h +4060% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +4060% (need +50..+300), 1h +4060% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.12 (need >=0.82)
- [[Rule F3]] PASS: liq $20,081 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 81/14=5.79 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 20.12 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -100.0%, 30m change -100.0%, first touch SL, hypothetical exit STOP -37.379% → LOSS
