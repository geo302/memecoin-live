---
near_miss: "NM-1376"
symbol: "Coin"
contract: "0xb20000000000000000000029620462b44201411F"
detected_at: "2026-12-17T07:56:15-05:00"
failed_check: "F4"
failed_detail: "buys/sells 169/89=1.90 (need >=2)"
margin_diff: -0.101
margin_diff_pct: -5.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 281.814
max_drawdown_pct: -14.477
chg_30m_pct: 105.238
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -16.17
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1376 Coin

Coin: [[Coin-b200411f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 169/89=1.90 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +111% (need +50..+300), 1h +1271% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.25 (need >=0.82)
- [[Rule F3]] PASS: liq $41,560 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 169/89=1.90 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.04 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 281.814%, max drawdown -14.477%, 30m change 105.238%, first touch SL, hypothetical exit STOP -16.17% → LOSS
