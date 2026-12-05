---
near_miss: "NM-0125"
symbol: "KEYINU"
contract: "0x31a5e22Cb6Cd0cCC75992e61324fB393e1f6D4E2"
detected_at: "2026-12-04T03:28:16-05:00"
failed_check: "F1"
failed_detail: "5m +370% (need +50..+150)"
margin_diff: 220.0
margin_diff_pct: 146.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 19.752
max_drawdown_pct: -9.924
chg_30m_pct: 4.997
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -11.708
hypothetical_outcome: "LOSS"
smart_wallet_count: 4
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0125 KEYINU

Coin: [[KEYINU-31a5d4e2]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +370% (need +50..+150)

## All checks
- [[Rule F1]] FAIL: 5m +370% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 0.90 (need >=0.82)
- [[Rule F3]] PASS: liq $51,368 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 91/41=2.22 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.33 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 19.752%, max drawdown -9.924%, 30m change 4.997%, first touch SL, hypothetical exit STOP -11.708% → LOSS
