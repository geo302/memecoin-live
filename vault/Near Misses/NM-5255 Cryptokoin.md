---
near_miss: "NM-5255"
symbol: "Cryptokoin"
contract: "0x77D50ED184a1da675c85f7a948D49A494Bfe7318"
detected_at: "2026-12-26T18:52:34-05:00"
failed_check: "F1"
failed_detail: "5m +407% (need +50..+300), 1h +407% (need <= +3500)"
margin_diff: 107.0
margin_diff_pct: 35.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -12.436
chg_30m_pct: -12.436
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -14.17
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-5255 Cryptokoin

Coin: [[Cryptokoin-77d57318]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +407% (need +50..+300), 1h +407% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +407% (need +50..+300), 1h +407% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $23,110 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 70/29=2.41 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.72 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -12.436%, 30m change -12.436%, first touch SL, hypothetical exit STOP -14.17% → LOSS
