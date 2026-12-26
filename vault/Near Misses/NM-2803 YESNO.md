---
near_miss: "NM-2803"
symbol: "YESNO"
contract: "0xD33061e0FD7243B83dc3728E34353af1884f7a5F"
detected_at: "2026-12-20T13:53:49-05:00"
failed_check: "F4"
failed_detail: "buys/sells 85/72=1.18 (need >=2)"
margin_diff: -0.819
margin_diff_pct: -40.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -11.848
chg_30m_pct: -11.848
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -13.593
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2803 YESNO

Coin: [[YESNO-d3307a5f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 85/72=1.18 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +216% (need +50..+300), 1h +216% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.90 (need >=0.82)
- [[Rule F3]] PASS: liq $41,444 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 85/72=1.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.26 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -11.848%, 30m change -11.848%, first touch SL, hypothetical exit STOP -13.593% → LOSS
