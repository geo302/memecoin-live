---
near_miss: "NM-0419"
symbol: "FLOW"
contract: "0x2d219dc1FEd9433659281D6E602942908e2F3CD5"
detected_at: "2026-12-11T10:38:01-05:00"
failed_check: "F1"
failed_detail: "5m +667% (need +50..+300), 1h +667% (need <= +3500)"
margin_diff: 367.0
margin_diff_pct: 122.33
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 40.292
max_drawdown_pct: -16.281
chg_30m_pct: 3.555
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -13.685
hypothetical_outcome: "LOSS"
smart_wallet_count: 0
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0419 FLOW

Coin: [[FLOW-2d213cd5]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +667% (need +50..+300), 1h +667% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +667% (need +50..+300), 1h +667% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $64,997 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 126/27=4.67 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 19.16 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 40.292%, max drawdown -16.281%, 30m change 3.555%, first touch SL, hypothetical exit STOP -13.685% → LOSS
