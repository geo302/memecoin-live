---
near_miss: "NM-2839"
symbol: "SVAG"
contract: "0x2D387bDD282B92c872A9543BB86d0519f60fAbb4"
detected_at: "2026-12-20T15:15:41-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.62 (need >=0.82)"
margin_diff: -0.202
margin_diff_pct: -24.63
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 208.576
max_drawdown_pct: -11.256
chg_30m_pct: 175.957
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -12.375
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-2839 SVAG

Coin: [[SVAG-2d38abb4]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.62 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +236% (need +50..+300), 1h +236% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.62 (need >=0.82)
- [[Rule F3]] PASS: liq $20,731 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 32/15=2.13 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.88 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 208.576%, max drawdown -11.256%, 30m change 175.957%, first touch SL, hypothetical exit STOP -12.375% → LOSS
