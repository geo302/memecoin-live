---
near_miss: "NM-0995"
symbol: "CLANK"
contract: "0xb200000000000000000000b7e091461c4f4A5336"
detected_at: "2026-12-16T02:55:27-05:00"
failed_check: "F4"
failed_detail: "buys/sells 163/109=1.50 (need >=2)"
margin_diff: -0.505
margin_diff_pct: -25.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -26.222
chg_30m_pct: -18.921
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -21.397
hypothetical_outcome: "LOSS"
smart_wallet_count: 68
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0995 CLANK

Coin: [[CLANK-b2005336]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 163/109=1.50 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +57.09% (need +50..+300), 1h +555% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.02 (need >=0.82)
- [[Rule F3]] PASS: liq $57,416 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 163/109=1.50 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.02 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -26.222%, 30m change -18.921%, first touch SL, hypothetical exit STOP -21.397% → LOSS
