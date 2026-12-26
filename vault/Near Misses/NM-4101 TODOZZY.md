---
near_miss: "NM-4101"
symbol: "TODOZZY"
contract: "0x25589F794E6dB724D258e6dDb2Ff6d1eBb87a8AA"
detected_at: "2026-12-24T00:11:00-05:00"
failed_check: "F4"
failed_detail: "buys/sells 90/90=1.00 (need >=2)"
margin_diff: -1.0
margin_diff_pct: -50.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -4.681
chg_30m_pct: -4.681
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -6.568
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4101 TODOZZY

Coin: [[TODOZZY-2558a8aa]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 90/90=1.00 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +227% (need +50..+300), 1h +227% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.24 (need >=0.82)
- [[Rule F3]] PASS: liq $41,607 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 90/90=1.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.24 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -4.681%, 30m change -4.681%, first touch neither, hypothetical exit F6_TIME -6.568% → LOSS
