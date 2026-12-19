---
near_miss: "NM-2147"
symbol: "NRT"
contract: "0x2530A60Ee8Fe8c2d1b874483cC92560FFEA3537E"
detected_at: "2026-12-19T04:52:20-05:00"
failed_check: "F1"
failed_detail: "5m +315% (need +50..+300), 1h +315% (need <= +3500)"
margin_diff: 15.0
margin_diff_pct: 5.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1117.03
max_drawdown_pct: -17.86
chg_30m_pct: 867.415
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -19.487
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-2147 NRT

Coin: [[NRT-2530537e]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +315% (need +50..+300), 1h +315% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +315% (need +50..+300), 1h +315% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $24,102 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 28/10=2.80 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.48 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 1117.03%, max drawdown -17.86%, 30m change 867.415%, first touch SL, hypothetical exit STOP -19.487% → LOSS
