---
near_miss: "NM-1380"
symbol: "Coin"
contract: "0xb20000000000000000000009e3430a0C0444C901"
detected_at: "2026-12-17T08:01:36-05:00"
failed_check: "F4"
failed_detail: "buys/sells 893/582=1.53 (need >=2)"
margin_diff: -0.466
margin_diff_pct: -23.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 39.812
max_drawdown_pct: -74.717
chg_30m_pct: -74.553
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -11.806
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1380 Coin

Coin: [[Coin-b200c901]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 893/582=1.53 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +114% (need +50..+300), 1h +1472% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 3.75 (need >=0.82)
- [[Rule F3]] PASS: liq $29,554 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 893/582=1.53 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.07 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 39.812%, max drawdown -74.717%, 30m change -74.553%, first touch SL, hypothetical exit STOP -11.806% → LOSS
