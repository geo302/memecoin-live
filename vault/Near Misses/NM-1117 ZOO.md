---
near_miss: "NM-1117"
symbol: "ZOO"
contract: "0x2CFa8805d945204d936d2D457b01196F81cB74FE"
detected_at: "2026-12-16T13:40:28-05:00"
failed_check: "F4"
failed_detail: "buys/sells 83/75=1.11 (need >=2)"
margin_diff: -0.893
margin_diff_pct: -44.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -5.935
chg_30m_pct: -5.935
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -7.798
hypothetical_outcome: "LOSS"
smart_wallet_count: 12
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1117 ZOO

Coin: [[ZOO-2cfa74fe]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 83/75=1.11 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +168% (need +50..+300), 1h +168% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.97 (need >=0.82)
- [[Rule F3]] PASS: liq $32,600 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 83/75=1.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.18 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -5.935%, 30m change -5.935%, first touch neither, hypothetical exit F6_TIME -7.798% → LOSS
