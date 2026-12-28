---
near_miss: "NM-3582"
symbol: "zANT"
contract: "0x71677Eff578AF6C25B7E99268cEf97bC7f08D904"
detected_at: "2026-12-22T15:46:27-05:00"
failed_check: "F4"
failed_detail: "buys/sells 73/60=1.22 (need >=2)"
margin_diff: -0.783
margin_diff_pct: -39.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -3.273
chg_30m_pct: -3.164
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -5.082
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3582 zANT

Coin: [[zANT-7167d904]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 73/60=1.22 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +221% (need +50..+300), 1h +221% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $40,881 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 73/60=1.22 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.32 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -3.273%, 30m change -3.164%, first touch neither, hypothetical exit F6_TIME -5.082% → LOSS
