---
near_miss: "NM-1119"
symbol: "Sorkincoin"
contract: "0xb200000000000000000000e8de33593B1A43b901"
detected_at: "2026-12-16T13:49:27-05:00"
failed_check: "F3"
failed_detail: "liq $15,976 (need >=$20,000; filter (c) >=$20,000 FAIL)"
margin_diff: -4024
margin_diff_pct: -20.12
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -81.358
chg_30m_pct: -81.358
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -15.612
hypothetical_outcome: "LOSS"
smart_wallet_count: 37
tags: ["near-miss", "failed/F3", "loss"]
---
# Near miss NM-1119 Sorkincoin

Coin: [[Sorkincoin-b200b901]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $15,976 (need >=$20,000; filter (c) >=$20,000 FAIL)

## All checks
- [[Rule F1]] PASS: 5m +74.57% (need +50..+300), 1h +477% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.02 (need >=0.82)
- [[Rule F3]] FAIL: liq $15,976 (need >=$20,000; filter (c) >=$20,000 FAIL)
- [[Rule F4]] PASS: buys/sells 303/149=2.03 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.08 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -81.358%, 30m change -81.358%, first touch SL, hypothetical exit STOP -15.612% → LOSS
