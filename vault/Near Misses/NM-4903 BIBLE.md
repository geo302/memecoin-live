---
near_miss: "NM-4903"
symbol: "BIBLE"
contract: "0xf1Fcd1faE11237412fDB7c2141D0002cabbB1b3f"
detected_at: "2026-12-25T23:05:47-05:00"
failed_check: "F4"
failed_detail: "buys/sells 124/98=1.27 (need >=2)"
margin_diff: -0.735
margin_diff_pct: -36.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: 0.0
chg_30m_pct: 0.0
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.98
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4903 BIBLE

Coin: [[BIBLE-f1fc1b3f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 124/98=1.27 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +101% (need +50..+300), 1h +623% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.53 (need >=0.82)
- [[Rule F3]] PASS: liq $27,282 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 124/98=1.27 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.06 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 0.0%, max drawdown 0.0%, 30m change 0.0%, first touch neither, hypothetical exit F6_TIME -1.98% → LOSS
