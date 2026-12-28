---
near_miss: "NM-0270"
symbol: "你好"
contract: "0xB20000000000000000000040E4C269E01D83a7c6"
detected_at: "2026-12-08T06:49:26-05:00"
failed_check: "F4"
failed_detail: "buys/sells 461/388=1.19 (need >=2)"
margin_diff: -0.812
margin_diff_pct: -40.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 3.72
max_drawdown_pct: -33.333
chg_30m_pct: 1.175
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -28.992
hypothetical_outcome: "LOSS"
smart_wallet_count: 74
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0270 coin

Coin: [[coin-b200a7c6]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 461/388=1.19 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +58.89% (need +50..+300), 1h +142% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 3.45 (need >=0.82)
- [[Rule F3]] PASS: liq $69,928 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 461/388=1.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.38 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 3.72%, max drawdown -33.333%, 30m change 1.175%, first touch SL, hypothetical exit STOP -28.992% → LOSS
