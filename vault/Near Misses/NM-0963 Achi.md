---
near_miss: "NM-0963"
symbol: "Achi"
contract: "0xfC73Cb00844D8a42b0B29ffc6C496EA7Adc1843F"
detected_at: "2026-12-16T00:51:03-05:00"
failed_check: "F4"
failed_detail: "buys/sells 110/84=1.31 (need >=2)"
margin_diff: -0.69
margin_diff_pct: -34.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -7.634
chg_30m_pct: -7.634
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -9.463
hypothetical_outcome: "LOSS"
smart_wallet_count: 19
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0963 Achi

Coin: [[Achi-fc73843f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 110/84=1.31 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +249% (need +50..+300), 1h +249% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.10 (need >=0.82)
- [[Rule F3]] PASS: liq $39,552 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 110/84=1.31 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.72 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -7.634%, 30m change -7.634%, first touch neither, hypothetical exit F6_TIME -9.463% → LOSS
