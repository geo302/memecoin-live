---
near_miss: "NM-4387"
symbol: "ANTSCI"
contract: "0xb200000000000000000000A004a2d2186B16E5E0"
detected_at: "2026-12-24T16:21:22-05:00"
failed_check: "F4"
failed_detail: "buys/sells 277/207=1.34 (need >=2)"
margin_diff: -0.662
margin_diff_pct: -33.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 20.574
max_drawdown_pct: -16.311
chg_30m_pct: -7.541
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -11.621
hypothetical_outcome: "LOSS"
smart_wallet_count: 80
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4387 ANTSCI

Coin: [[ANTSCI-b200e5e0]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 277/207=1.34 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +52.77% (need +50..+300), 1h +116% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.93 (need >=0.82)
- [[Rule F3]] PASS: liq $61,847 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 277/207=1.34 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.61 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, hp n/r]

## 30-minute tracking
status done, max gain 20.574%, max drawdown -16.311%, 30m change -7.541%, first touch SL, hypothetical exit STOP -11.621% → LOSS
