---
near_miss: "NM-4371"
symbol: "ANTSCI"
contract: "0xb200000000000000000000A004a2d2186B16E5E0"
detected_at: "2026-12-24T15:29:05-05:00"
failed_check: "F4"
failed_detail: "buys/sells 188/171=1.10 (need >=2)"
margin_diff: -0.901
margin_diff_pct: -45.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -48.335
chg_30m_pct: -27.741
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -17.826
hypothetical_outcome: "LOSS"
smart_wallet_count: 80
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4371 ANTSCI

Coin: [[ANTSCI-b200e5e0]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 188/171=1.10 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +65.56% (need +50..+300), 1h +102% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.30 (need >=0.82)
- [[Rule F3]] PASS: liq $58,418 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 188/171=1.10 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.5 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, hp n/r]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -48.335%, 30m change -27.741%, first touch SL, hypothetical exit STOP -17.826% → LOSS
