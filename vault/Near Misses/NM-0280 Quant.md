---
near_miss: "NM-0280"
symbol: "Quant"
contract: "0xB200000000000000000000C3106ccf3Bc5357101"
detected_at: "2026-12-08T10:26:29-05:00"
failed_check: "F3"
failed_detail: "liq $11,939 (need >=$20,000; filter (c) >=$20,000 FAIL)"
margin_diff: -8061
margin_diff_pct: -40.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -75.409
chg_30m_pct: -75.378
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -75.872
hypothetical_outcome: "LOSS"
smart_wallet_count: 0
tags: ["near-miss", "failed/F3", "loss"]
---
# Near miss NM-0280 Quant

Coin: [[Quant-b2007101]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $11,939 (need >=$20,000; filter (c) >=$20,000 FAIL)

## All checks
- [[Rule F1]] PASS: 5m +192% (need +50..+300), 1h +192% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] FAIL: liq $11,939 (need >=$20,000; filter (c) >=$20,000 FAIL)
- [[Rule F4]] PASS: buys/sells 77/11=7.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.93 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -75.409%, 30m change -75.378%, first touch SL, hypothetical exit STOP -75.872% → LOSS
