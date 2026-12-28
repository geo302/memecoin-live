---
near_miss: "NM-0395"
symbol: "DOF"
contract: "0xb200000000000000000000fdC3eED3cb435C3501"
detected_at: "2026-12-10T14:13:27-05:00"
failed_check: "F3"
failed_detail: "liq $16,249 (need >=$20,000; filter (c) >=$20,000 FAIL)"
margin_diff: -3751
margin_diff_pct: -18.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -85.302
chg_30m_pct: -85.302
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -85.581
hypothetical_outcome: "LOSS"
smart_wallet_count: 28
tags: ["near-miss", "failed/F3", "loss"]
---
# Near miss NM-0395 DOF

Coin: [[DOF-b2003501]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $16,249 (need >=$20,000; filter (c) >=$20,000 FAIL)

## All checks
- [[Rule F1]] PASS: 5m +212% (need +50..+300), 1h +382% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.10 (need >=0.82)
- [[Rule F3]] FAIL: liq $16,249 (need >=$20,000; filter (c) >=$20,000 FAIL)
- [[Rule F4]] PASS: buys/sells 161/20=8.05 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 17.1 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -85.302%, 30m change -85.302%, first touch SL, hypothetical exit STOP -85.581% → LOSS
