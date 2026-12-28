---
near_miss: "NM-1123"
symbol: "Sorkincoin"
contract: "0xc681D869C6C6f7E374490Be7C9e3E87Af4f9885C"
detected_at: "2026-12-16T13:59:58-05:00"
failed_check: "F4"
failed_detail: "buys/sells 89/51=1.75 (need >=2)"
margin_diff: -0.255
margin_diff_pct: -12.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 26.562
max_drawdown_pct: -24.507
chg_30m_pct: -7.254
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -12.481
hypothetical_outcome: "LOSS"
smart_wallet_count: 42
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1123 Sorkincoin

Coin: [[Sorkincoin-c681885c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 89/51=1.75 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +58.46% (need +50..+300), 1h +795% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.33 (need >=0.82)
- [[Rule F3]] PASS: liq $26,682 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 89/51=1.75 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.82 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 26.562%, max drawdown -24.507%, 30m change -7.254%, first touch SL, hypothetical exit STOP -12.481% → LOSS
