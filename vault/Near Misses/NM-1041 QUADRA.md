---
near_miss: "NM-1041"
symbol: "QUADRA"
contract: "0x5c48f68B1CCe6961f8ddB7DC105A059D6D4d888E"
detected_at: "2026-12-16T06:33:45-05:00"
failed_check: "F4"
failed_detail: "buys/sells 226/158=1.43 (need >=2)"
margin_diff: -0.57
margin_diff_pct: -28.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 109.166
max_drawdown_pct: -23.359
chg_30m_pct: 39.042
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -18.923
hypothetical_outcome: "LOSS"
smart_wallet_count: 80
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1041 QUADRA

Coin: [[QUADRA-5c48888e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 226/158=1.43 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +70.81% (need +50..+300), 1h +822% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.56 (need >=0.82)
- [[Rule F3]] PASS: liq $34,800 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 226/158=1.43 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.42 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 109.166%, max drawdown -23.359%, 30m change 39.042%, first touch SL, hypothetical exit STOP -18.923% → LOSS
