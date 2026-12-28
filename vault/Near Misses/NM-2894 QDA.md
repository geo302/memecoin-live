---
near_miss: "NM-2894"
symbol: "QDA"
contract: "0xb20000000000000000000068bF4eC1B5d2eD68e4"
detected_at: "2026-12-20T18:12:15-05:00"
failed_check: "F4"
failed_detail: "buys/sells 241/128=1.88 (need >=2)"
margin_diff: -0.117
margin_diff_pct: -5.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 10.192
max_drawdown_pct: -67.613
chg_30m_pct: -67.613
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -10.988
hypothetical_outcome: "LOSS"
smart_wallet_count: 29
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2894 QDA

Coin: [[QDA-b20068e4]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 241/128=1.88 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +92.05% (need +50..+300), 1h +369% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.59 (need >=0.82)
- [[Rule F3]] PASS: liq $25,464 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 241/128=1.88 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.36 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 10.192%, max drawdown -67.613%, 30m change -67.613%, first touch SL, hypothetical exit STOP -10.988% → LOSS
