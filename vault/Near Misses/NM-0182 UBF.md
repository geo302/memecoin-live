---
near_miss: "NM-0182"
symbol: "UBF"
contract: "0xf8f555963dFc2d0EC29FbDF4cACa5Da0C6d51065"
detected_at: "2026-12-06T09:57:16-05:00"
failed_check: "F1"
failed_detail: "5m +542% (need +50..+300)"
margin_diff: 242.0
margin_diff_pct: 80.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 543.648
max_drawdown_pct: -30.594
chg_30m_pct: 491.492
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -31.969
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0182 UBF

Coin: [[UBF-f8f51065]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +542% (need +50..+300)

## All checks
- [[Rule F1]] FAIL: 5m +542% (need +50..+300)
- [[Rule F2]] PASS: vol1h/liq 0.90 (need >=0.82)
- [[Rule F3]] PASS: liq $21,198 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 31/6=5.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 19.9 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 543.648%, max drawdown -30.594%, 30m change 491.492%, first touch SL, hypothetical exit STOP -31.969% → LOSS
