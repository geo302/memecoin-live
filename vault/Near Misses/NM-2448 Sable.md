---
near_miss: "NM-2448"
symbol: "Sable"
contract: "0xb200000000000000000000ABd712BF7c5B338A04"
detected_at: "2026-12-19T19:34:36-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.75 (need >=0.82)"
margin_diff: -0.072
margin_diff_pct: -8.78
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 32.317
max_drawdown_pct: -13.832
chg_30m_pct: -12.103
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -11.964
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-2448 Sable

Coin: [[Sable-b2008a04]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.75 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +299% (need +50..+300), 1h +304% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.75 (need >=0.82)
- [[Rule F3]] PASS: liq $23,675 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 158/66=2.39 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.54 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 32.317%, max drawdown -13.832%, 30m change -12.103%, first touch SL, hypothetical exit STOP -11.964% → LOSS
