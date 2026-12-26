---
near_miss: "NM-0572"
symbol: "ape"
contract: "0xFdC8DABE9C6821BC488793325b1271721CB381e6"
detected_at: "2026-12-13T03:06:26-05:00"
failed_check: "F1"
failed_detail: "5m +546% (need +50..+300), 1h +546% (need <= +3500)"
margin_diff: 246.0
margin_diff_pct: 82.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 5.315
max_drawdown_pct: -3.287
chg_30m_pct: -3.287
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -5.203
hypothetical_outcome: "LOSS"
smart_wallet_count: 23
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0572 ape

Coin: [[ape-fdc881e6]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +546% (need +50..+300), 1h +546% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +546% (need +50..+300), 1h +546% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.98 (need >=0.82)
- [[Rule F3]] PASS: liq $24,658 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 60/28=2.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.26 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 5.315%, max drawdown -3.287%, 30m change -3.287%, first touch neither, hypothetical exit F6_TIME -5.203% → LOSS
