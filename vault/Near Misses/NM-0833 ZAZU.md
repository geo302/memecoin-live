---
near_miss: "NM-0833"
symbol: "ZAZU"
contract: "0x274ad9B8Af662632370C0B1dFf5DFa21fE55c268"
detected_at: "2026-12-15T14:15:21-05:00"
failed_check: "F4"
failed_detail: "buys/sells 79/75=1.05 (need >=2)"
margin_diff: -0.947
margin_diff_pct: -47.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -9.586
chg_30m_pct: -9.586
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -11.376
hypothetical_outcome: "LOSS"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0833 ZAZU

Coin: [[ZAZU-274ac268]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 79/75=1.05 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +160% (need +50..+300), 1h +160% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.97 (need >=0.82)
- [[Rule F3]] PASS: liq $34,140 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 79/75=1.05 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.08 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -9.586%, 30m change -9.586%, first touch SL, hypothetical exit STOP -11.376% → LOSS
