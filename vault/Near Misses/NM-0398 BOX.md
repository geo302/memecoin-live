---
near_miss: "NM-0398"
symbol: "BOX"
contract: "0x1a8666f3108328C3C8A005991c73E8A4B1aa2A8E"
detected_at: "2026-12-10T18:09:35-05:00"
failed_check: "F4"
failed_detail: "buys/sells 89/45=1.98 (need >=2)"
margin_diff: -0.022
margin_diff_pct: -1.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 104.291
max_drawdown_pct: -82.562
chg_30m_pct: 104.291
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -10.955
hypothetical_outcome: "LOSS"
smart_wallet_count: 38
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0398 BOX

Coin: [[BOX-1a862a8e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 89/45=1.98 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +69.63% (need +50..+300), 1h +475% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.98 (need >=0.82)
- [[Rule F3]] PASS: liq $27,543 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 89/45=1.98 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.94 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 104.291%, max drawdown -82.562%, 30m change 104.291%, first touch SL, hypothetical exit STOP -10.955% → LOSS
