---
near_miss: "NM-2680"
symbol: "RLHF"
contract: "0xb200000000000000000000390CB37b213fE98792"
detected_at: "2026-12-20T08:08:42-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.39 (need >=0.82)"
margin_diff: -0.433
margin_diff_pct: -52.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 89.24
max_drawdown_pct: -16.069
chg_30m_pct: 89.24
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -17.731
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-2680 RLHF

Coin: [[RLHF-b2008792]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.39 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +172% (need +50..+300), 1h +172% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.39 (need >=0.82)
- [[Rule F3]] PASS: liq $35,819 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 25/5=5.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 19.39 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 89.24%, max drawdown -16.069%, 30m change 89.24%, first touch SL, hypothetical exit STOP -17.731% → LOSS
