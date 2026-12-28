---
near_miss: "NM-3279"
symbol: "GOOSE"
contract: "0x4339E60CD4725e9b5B4c93D01D5d50004dBE0686"
detected_at: "2026-12-21T21:26:51-05:00"
failed_check: "F1"
failed_detail: "5m +84.43% (need +50..+300), 1h +4630% (need <= +3500)"
margin_diff: 0
margin_diff_pct: 0.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 192.38
max_drawdown_pct: -30.912
chg_30m_pct: 152.948
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -24.189
hypothetical_outcome: "LOSS"
smart_wallet_count: 33
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-3279 GOOSE

Coin: [[GOOSE-43390686]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +84.43% (need +50..+300), 1h +4630% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +84.43% (need +50..+300), 1h +4630% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.62 (need >=0.82)
- [[Rule F3]] PASS: liq $20,226 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 272/63=4.32 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 20.26 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 192.38%, max drawdown -30.912%, 30m change 152.948%, first touch SL, hypothetical exit STOP -24.189% → LOSS
