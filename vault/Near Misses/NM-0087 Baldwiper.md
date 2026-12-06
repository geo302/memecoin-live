---
near_miss: "NM-0087"
symbol: "Baldwiper"
contract: "0x93369446Ae053ECc855A0db445bb3F99341bF901"
detected_at: "2026-12-01T10:08:15-05:00"
failed_check: "F4"
failed_detail: "buys/sells 388/273=1.42 (need >=2)"
margin_diff: -0.579
margin_diff_pct: -28.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 5.513
max_drawdown_pct: -13.815
chg_30m_pct: -8.682
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -13.658
hypothetical_outcome: "LOSS"
smart_wallet_count: 71
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0087 Baldwiper

Coin: [[Baldwiper-9336f901]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 388/273=1.42 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +50.43% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 3.75 (need >=0.82)
- [[Rule F3]] PASS: liq $61,854 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 388/273=1.42 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.84 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 5.513%, max drawdown -13.815%, 30m change -8.682%, first touch SL, hypothetical exit STOP -13.658% → LOSS
