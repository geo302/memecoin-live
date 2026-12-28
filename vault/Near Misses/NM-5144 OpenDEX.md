---
near_miss: "NM-5144"
symbol: "OpenDEX"
contract: "0x83575873298492Be42644711662B0F5d427517F5"
detected_at: "2026-12-26T13:05:26-05:00"
failed_check: "F1"
failed_detail: "5m +366% (need +50..+300), 1h +366% (need <= +3500)"
margin_diff: 66.0
margin_diff_pct: 22.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -39.299
chg_30m_pct: -39.299
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -18.308
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-5144 OpenDEX

Coin: [[OpenDEX-835717f5]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +366% (need +50..+300), 1h +366% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +366% (need +50..+300), 1h +366% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $22,171 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 59/25=2.36 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.64 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -39.299%, 30m change -39.299%, first touch SL, hypothetical exit STOP -18.308% → LOSS
