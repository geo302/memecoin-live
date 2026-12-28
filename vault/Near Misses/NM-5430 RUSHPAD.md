---
near_miss: "NM-5430"
symbol: "RUSHPAD"
contract: "0xdFb842d32F4a2f5CE909C5704D8FEd6914b4085F"
detected_at: "2026-12-27T18:31:46-05:00"
failed_check: "F4"
failed_detail: "buys/sells 138/102=1.35 (need >=2)"
margin_diff: -0.647
margin_diff_pct: -32.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -3.323
chg_30m_pct: -3.323
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -5.237
hypothetical_outcome: "LOSS"
smart_wallet_count: 15
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-5430 RUSHPAD

Coin: [[RUSHPAD-dfb8085f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 138/102=1.35 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +271% (need +50..+300), 1h +271% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.41 (need >=0.82)
- [[Rule F3]] PASS: liq $45,561 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 138/102=1.35 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.11 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -3.323%, 30m change -3.323%, first touch neither, hypothetical exit F6_TIME -5.237% → LOSS
