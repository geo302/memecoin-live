---
near_miss: "NM-1560"
symbol: "Ollie"
contract: "0xAd29db798AB60cA6FBbfFC4d88f1B1295DB739E6"
detected_at: "2026-12-17T18:47:15-05:00"
failed_check: "F4"
failed_detail: "buys/sells 74/57=1.30 (need >=2)"
margin_diff: -0.702
margin_diff_pct: -35.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -0.665
chg_30m_pct: -0.665
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -2.632
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1560 Ollie

Coin: [[Ollie-ad2939e6]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 74/57=1.30 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +179% (need +50..+300), 1h +179% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.82 (need >=0.82)
- [[Rule F3]] PASS: liq $36,044 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 74/57=1.30 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.42 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -0.665%, 30m change -0.665%, first touch neither, hypothetical exit F6_TIME -2.632% → LOSS
