---
near_miss: "NM-0317"
symbol: "土狗"
contract: "0xB2000000000000000000004E3a5B09680CF02558"
detected_at: "2026-12-09T07:58:55-05:00"
failed_check: "F4"
failed_detail: "buys/sells 327/239=1.37 (need >=2)"
margin_diff: -0.632
margin_diff_pct: -31.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -50.693
chg_30m_pct: -43.384
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -13.463
hypothetical_outcome: "LOSS"
smart_wallet_count: 32
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0317 coin

Coin: [[coin-b2002558]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 327/239=1.37 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +74.68% (need +50..+300), 1h +2761% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.34 (need >=0.82)
- [[Rule F3]] PASS: liq $28,460 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 327/239=1.37 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.07 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -50.693%, 30m change -43.384%, first touch SL, hypothetical exit STOP -13.463% → LOSS
