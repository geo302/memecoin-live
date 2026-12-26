---
near_miss: "NM-2326"
symbol: "Research"
contract: "0xB2000000000000000000000E6c05De9bcD4Fc774"
detected_at: "2026-12-19T13:23:48-05:00"
failed_check: "F4"
failed_detail: "buys/sells 339/217=1.56 (need >=2)"
margin_diff: -0.438
margin_diff_pct: -21.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 24.982
max_drawdown_pct: -44.814
chg_30m_pct: 10.837
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -24.605
hypothetical_outcome: "LOSS"
smart_wallet_count: 75
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2326 Research

Coin: [[Research-b200c774]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 339/217=1.56 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +69.24% (need +50..+300), 1h +823% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.91 (need >=0.82)
- [[Rule F3]] PASS: liq $78,883 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 339/217=1.56 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.04 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 24.982%, max drawdown -44.814%, 30m change 10.837%, first touch SL, hypothetical exit STOP -24.605% → LOSS
