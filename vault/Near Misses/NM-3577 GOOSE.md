---
near_miss: "NM-3577"
symbol: "GOOSE"
contract: "0xb20000000000000000000095f8979C555920049F"
detected_at: "2026-12-22T15:31:17-05:00"
failed_check: "F4"
failed_detail: "buys/sells 218/146=1.49 (need >=2)"
margin_diff: -0.507
margin_diff_pct: -25.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -18.314
chg_30m_pct: -7.642
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -7.596
hypothetical_outcome: "LOSS"
smart_wallet_count: 80
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3577 GOOSE

Coin: [[GOOSE-b200049f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 218/146=1.49 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +64.81% (need +50..+300), 1h +850% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.83 (need >=0.82)
- [[Rule F3]] PASS: liq $57,807 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 218/146=1.49 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.81 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, hp n/r]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -18.314%, 30m change -7.642%, first touch SL, hypothetical exit F6_TIME -7.596% → LOSS
