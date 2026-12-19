---
near_miss: "NM-0641"
symbol: "ORDILINK"
contract: "0x8DF2AC187D9Af94Cbd60b731C7d25bF38AB14654"
detected_at: "2026-12-13T13:39:40-05:00"
failed_check: "F4"
failed_detail: "buys/sells 196/132=1.48 (need >=2)"
margin_diff: -0.515
margin_diff_pct: -25.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 27.685
max_drawdown_pct: -36.065
chg_30m_pct: -26.046
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -12.481
hypothetical_outcome: "LOSS"
smart_wallet_count: 80
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0641 ORDILINK

Coin: [[ORDILINK-8df24654]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 196/132=1.48 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +70.98% (need +50..+300), 1h +287% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.48 (need >=0.82)
- [[Rule F3]] PASS: liq $42,136 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 196/132=1.48 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.45 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 27.685%, max drawdown -36.065%, 30m change -26.046%, first touch SL, hypothetical exit STOP -12.481% → LOSS
