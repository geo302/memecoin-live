---
near_miss: "NM-4787"
symbol: "TAPP"
contract: "0x4D275Ea7bd9d133f30E6659566d199F9DD1A04da"
detected_at: "2026-12-25T17:15:01-05:00"
failed_check: "F4"
failed_detail: "buys/sells 91/69=1.32 (need >=2)"
margin_diff: -0.681
margin_diff_pct: -34.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 2.113
max_drawdown_pct: -1.817
chg_30m_pct: -0.972
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -2.933
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4787 TAPP

Coin: [[TAPP-4d2704da]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 91/69=1.32 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +294% (need +50..+300), 1h +294% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.00 (need >=0.82)
- [[Rule F3]] PASS: liq $47,777 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 91/69=1.32 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.64 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 2.113%, max drawdown -1.817%, 30m change -0.972%, first touch neither, hypothetical exit F6_TIME -2.933% → LOSS
