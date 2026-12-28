---
near_miss: "NM-3849"
symbol: "ZPAD"
contract: "0x9ae736ED6B00a6268272a31714eD8221A12d5d59"
detected_at: "2026-12-23T08:25:41-05:00"
failed_check: "F4"
failed_detail: "buys/sells 63/50=1.26 (need >=2)"
margin_diff: -0.74
margin_diff_pct: -37.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 22.644
max_drawdown_pct: -24.881
chg_30m_pct: 17.559
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -26.369
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3849 ZPAD

Coin: [[ZPAD-9ae75d59]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 63/50=1.26 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +159% (need +50..+300), 1h +159% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $36,716 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 63/50=1.26 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.35 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 22.644%, max drawdown -24.881%, 30m change 17.559%, first touch SL, hypothetical exit STOP -26.369% → LOSS
