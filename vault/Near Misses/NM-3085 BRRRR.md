---
near_miss: "NM-3085"
symbol: "BRRRR"
contract: "0x23be2F0814611A97bbBB6CF14C351357ce883fd4"
detected_at: "2026-12-21T08:22:12-05:00"
failed_check: "F4"
failed_detail: "buys/sells 392/214=1.83 (need >=2)"
margin_diff: -0.168
margin_diff_pct: -8.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 116.97
max_drawdown_pct: -11.026
chg_30m_pct: 116.97
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -12.788
hypothetical_outcome: "LOSS"
smart_wallet_count: 80
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3085 BRRRR

Coin: [[BRRRR-23be3fd4]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 392/214=1.83 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +57.18% (need +50..+300), 1h +3008% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 3.26 (need >=0.82)
- [[Rule F3]] PASS: liq $67,914 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 392/214=1.83 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.66 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 116.97%, max drawdown -11.026%, 30m change 116.97%, first touch SL, hypothetical exit STOP -12.788% → LOSS
