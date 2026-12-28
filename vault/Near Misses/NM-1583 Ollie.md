---
near_miss: "NM-1583"
symbol: "Ollie"
contract: "0xE999312f06359C3682ac266DFd4f8302a88Dca77"
detected_at: "2026-12-17T20:10:54-05:00"
failed_check: "F4"
failed_detail: "buys/sells 88/87=1.01 (need >=2)"
margin_diff: -0.989
margin_diff_pct: -49.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 2.812
max_drawdown_pct: -13.892
chg_30m_pct: -13.892
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -15.597
hypothetical_outcome: "LOSS"
smart_wallet_count: 28
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1583 Ollie

Coin: [[Ollie-e999ca77]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 88/87=1.01 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +226% (need +50..+300), 1h +226% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.10 (need >=0.82)
- [[Rule F3]] PASS: liq $39,381 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 88/87=1.01 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.12 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 2.812%, max drawdown -13.892%, 30m change -13.892%, first touch SL, hypothetical exit STOP -15.597% → LOSS
