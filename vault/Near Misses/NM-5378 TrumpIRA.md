---
near_miss: "NM-5378"
symbol: "TrumpIRA"
contract: "0xFB499d89ddE88B91e7fF90b623286E441195c262"
detected_at: "2026-12-27T01:57:25-05:00"
failed_check: "F4"
failed_detail: "buys/sells 121/71=1.70 (need >=2)"
margin_diff: -0.296
margin_diff_pct: -14.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 16.513
max_drawdown_pct: 0.0
chg_30m_pct: 16.513
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 14.206
hypothetical_outcome: "WIN"
smart_wallet_count: 19
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-5378 TrumpIRA

Coin: [[TrumpIRA-fb49c262]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 121/71=1.70 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +211% (need +50..+300), 1h +211% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.13 (need >=0.82)
- [[Rule F3]] PASS: liq $41,942 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 121/71=1.70 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.54 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 16.513%, max drawdown 0.0%, 30m change 16.513%, first touch neither, hypothetical exit TIME_30M 14.206% → WIN
