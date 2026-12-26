---
near_miss: "NM-1331"
symbol: "ETHER"
contract: "0xFf4d988E5950411B90BB55e7B3C57F3f7bDF519E"
detected_at: "2026-12-17T05:24:22-05:00"
failed_check: "F4"
failed_detail: "buys/sells 260/150=1.73 (need >=2)"
margin_diff: -0.267
margin_diff_pct: -13.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 8.279
max_drawdown_pct: -14.123
chg_30m_pct: -1.485
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -14.776
hypothetical_outcome: "LOSS"
smart_wallet_count: 77
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1331 ETHER

Coin: [[ETHER-ff4d519e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 260/150=1.73 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +50.72% (need +50..+300), 1h +1227% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 3.35 (need >=0.82)
- [[Rule F3]] PASS: liq $39,931 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 260/150=1.73 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.47 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 8.279%, max drawdown -14.123%, 30m change -1.485%, first touch SL, hypothetical exit STOP -14.776% → LOSS
