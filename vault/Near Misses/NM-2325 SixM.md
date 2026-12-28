---
near_miss: "NM-2325"
symbol: "SixM"
contract: "0xC0e5E6E00C7CF92CC3722fcA5798979Ba5989FBC"
detected_at: "2026-12-19T13:17:25-05:00"
failed_check: "F4"
failed_detail: "buys/sells 131/94=1.39 (need >=2)"
margin_diff: -0.606
margin_diff_pct: -30.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -5.628
chg_30m_pct: -5.628
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -7.497
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2325 SixM

Coin: [[SixM-c0e59fbc]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 131/94=1.39 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +134% (need +50..+300), 1h +942% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.80 (need >=0.82)
- [[Rule F3]] PASS: liq $32,246 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 131/94=1.39 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.59 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -5.628%, 30m change -5.628%, first touch neither, hypothetical exit F6_TIME -7.497% → LOSS
