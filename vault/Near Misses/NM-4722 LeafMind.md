---
near_miss: "NM-4722"
symbol: "LeafMind"
contract: "0x474c4576b7fE2633a339a8ED88D87E02bebE3986"
detected_at: "2026-12-25T12:32:54-05:00"
failed_check: "F1"
failed_detail: "5m +667% (need +50..+300), 1h +667% (need <= +3500)"
margin_diff: 367.0
margin_diff_pct: 122.33
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 397.407
max_drawdown_pct: -50.467
chg_30m_pct: 261.751
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -51.448
hypothetical_outcome: "LOSS"
smart_wallet_count: 33
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-4722 LeafMind

Coin: [[LeafMind-474c3986]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +667% (need +50..+300), 1h +667% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +667% (need +50..+300), 1h +667% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.00 (need >=0.82)
- [[Rule F3]] PASS: liq $28,510 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 55/19=2.89 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.79 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 397.407%, max drawdown -50.467%, 30m change 261.751%, first touch SL, hypothetical exit STOP -51.448% → LOSS
